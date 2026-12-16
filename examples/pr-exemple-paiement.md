# PR d'exemple : paiement par carte

PR fabriquée pour tester Review Workout, avec 9 défauts volontaires.

```diff
PR #128 — Ajout du paiement par carte
Auteur : Sam · 5 fichiers · +312 −4
Description : "Ajoute le paiement par carte via BankAPI, avec webhook de confirmation et remboursement."

diff --git a/migrations/0042_payments.sql b/migrations/0042_payments.sql
new file mode 100644
+++ b/migrations/0042_payments.sql
@@ -0,0 +1,14 @@
+CREATE TABLE payments (
+  id SERIAL PRIMARY KEY,
+  order_id INTEGER NOT NULL REFERENCES orders(id),
+  amount FLOAT NOT NULL,
+  currency VARCHAR(3) NOT NULL DEFAULT 'EUR',
+  status VARCHAR(20) NOT NULL,
+  bank_ref VARCHAR(64),
+  created_at TIMESTAMP DEFAULT NOW()
+);
+
+ALTER TABLE orders ADD COLUMN paid BOOLEAN NOT NULL DEFAULT false;
+UPDATE orders SET paid = true WHERE status = 'completed';
+CREATE INDEX idx_orders_paid ON orders(paid);
+
diff --git a/src/payment/PaymentService.ts b/src/payment/PaymentService.ts
new file mode 100644
+++ b/src/payment/PaymentService.ts
@@ -0,0 +1,78 @@
+import { BankAPI } from "../bank/BankAPI";
+import { db } from "../db";
+import { logger } from "../logger";
+
+export class PaymentService {
+  constructor(private bank: BankAPI) {}
+
+  async pay(orderId: number, cardToken: string) {
+    const order = await db.orders.find(orderId);
+    const amount = order.items.reduce((s, i) => s + i.price * i.qty, 0) * 1.2; // TVA
+    logger.info(`Paiement commande ${orderId} carte ${cardToken} montant ${amount}`);
+    const res = await this.bank.charge({ token: cardToken, amount: amount });
+    await db.payments.insert({
+      order_id: orderId,
+      amount: amount,
+      status: res.ok ? "pending" : "failed",
+      bank_ref: res.ref,
+    });
+    return res.ok;
+  }
+
+  async onBankWebhook(event: { ref: string; status: string }) {
+    const p = await db.payments.findBy({ bank_ref: event.ref });
+    if (event.status === "succeeded") {
+      await db.payments.update(p.id, { status: "paid" });
+      await db.orders.update(p.order_id, { paid: true });
+      await this.sendInvoice(p.order_id);
+    }
+  }
+
+  async refund(paymentId: number, amount: number) {
+    const p = await db.payments.find(paymentId);
+    const res = await this.bank.refund({ ref: p.bank_ref, amount });
+    if (res.ok) {
+      await db.payments.update(p.id, { status: "refunded" });
+    }
+    return res.ok;
+  }
+
+  private async sendInvoice(orderId: number) {
+    // TODO
+  }
+}
diff --git a/src/api/PaymentController.ts b/src/api/PaymentController.ts
new file mode 100644
+++ b/src/api/PaymentController.ts
@@ -0,0 +1,40 @@
+import { Router } from "express";
+import { PaymentService } from "../payment/PaymentService";
+
+export function paymentRoutes(service: PaymentService) {
+  const r = Router();
+
+  r.post("/orders/:id/pay", async (req, res) => {
+    const ok = await service.pay(Number(req.params.id), req.body.cardToken);
+    res.json({ ok });
+  });
+
+  r.post("/webhooks/bank", async (req, res) => {
+    await service.onBankWebhook(req.body);
+    res.sendStatus(200);
+  });
+
+  r.post("/payments/:id/refund", async (req, res) => {
+    const ok = await service.refund(Number(req.params.id), req.body.amount);
+    res.json({ ok });
+  });
+
+  return r;
+}
diff --git a/tests/payment.spec.ts b/tests/payment.spec.ts
new file mode 100644
+++ b/tests/payment.spec.ts
@@ -0,0 +1,22 @@
+describe("PaymentService", () => {
+  it("paie une commande", async () => {
+    const bank = { charge: async () => ({ ok: true, ref: "r1" }) } as any;
+    const s = new PaymentService(bank);
+    expect(await s.pay(1, "tok_123")).toBe(true);
+  });
+});
```

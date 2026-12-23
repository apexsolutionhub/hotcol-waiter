# HostPilot Waiter

Waiter portal for Café and Restaurant properties with Apex `waiterOrderingEnabled`.

## Local run

1. Apply shared DB schema from **hotcol-user/BackEnd**:
   ```bash
   npx prisma db push --accept-data-loss
   ```
   (Adds waiter `passkey` / `isActive`, tenant flags, payment-approval model.)

2. Shared API from **hotcol-user/BackEnd** (port **4000**):
   ```bash
   cd ../hotcol-user/BackEnd
   npm install
   npm run dev
   ```

3. Frontend — set `NEXT_PUBLIC_GRAPHQL_URL=http://localhost:4000/graphql` in `.env.local`, then:
   ```bash
   npm run dev
   ```

## Notes

- Login is **6-digit passkey only** (globally unique).
- Waiter never marks orders paid; optional payment-approval requests go to cashier.

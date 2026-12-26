---
'angular-generators-schematic': minor
---

The interceptor that `http-interceptor` generates now retries only `GET`, `HEAD` and `OPTIONS`. Before,
it also sent a failed `POST`, `PUT`, `PATCH` or `DELETE` again, which could repeat a charge or an order
that the server had already processed.

If your backend can safely receive the same request twice, add that method to `IDEMPOTENT_METHODS` in
the generated file.

The wait between retries now has a random part, so that many clients do not retry at the same moment.

Interceptors you have already generated do not change. To get this behavior, generate them again.

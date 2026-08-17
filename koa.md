# koa

The Koa port of the [middleware family](Middleware-ports): `cognito-toolkit/koa`.

```ts
import {makeAuth} from 'cognito-toolkit/koa';

function makeAuth<Payload extends object = JwtPayload>(options: AuthOptions<Payload>): Auth<Payload>;

interface Auth<Payload> {
  getUser: Middleware; // ctx.state[stateUserProperty] = AuthUser | null
  isAuthenticated: Middleware;
  hasGroup(group: string): Middleware;
  hasScope(scope: string): Middleware;
  isAllowed(validator: (ctx: Context, groups: string[], scopes: string[]) => boolean | Promise<boolean>): Middleware;
  setAuthCookie(ctx: Context, cookieOptions?: CookieOptions): void;
  stateUserProperty: string;
}

type AuthUser<Payload> = Payload & {
  _token: string; // the raw JWT
  setAuthCookie(ctx: Context, cookieOptions?: CookieOptions): void; // bound helper
};
```

Options: see [Middleware ports § Options](Middleware-ports#options-all-ports). Types come from `@types/koa`; the payload type flows from the verifier.

## Example

```js
import Koa from 'koa';
import Router from 'koa-router';
import {CognitoJwtVerifier} from 'cognito-toolkit';
import {makeAuth} from 'cognito-toolkit/koa';

const verifier = CognitoJwtVerifier.create({userPoolId: 'us-east-1_MY_POOL', clientId: 'my-app-client', tokenUse: 'access'});
const auth = makeAuth({verifier, setAuthCookieOptions: {}}); // {} is meaningful: refresh the cookie, take the defaults

const app = new Koa();
app.use(auth.getUser); // authenticate every request

const router = new Router();
router.get('/open', ctx => (ctx.body = 'anyone'));
router.get('/mine', auth.isAuthenticated, ctx => (ctx.body = ctx.state.user));
router.post('/write', auth.hasScope('write'), ctx => (ctx.body = 'scoped'));
router.post('/admin', auth.hasGroup('admins'), ctx => (ctx.body = 'grouped'));
router.get(
  '/read-or-write',
  auth.isAllowed(async (ctx, groups, scopes) => ctx.method === 'GET' || scopes.includes('write')),
  ctx => (ctx.body = 'ok')
);
app.use(router.routes()).use(router.allowedMethods());
```

## Port specifics

- Cookies are read and written through `ctx.cookies` — no extra middleware needed.
- The automatic auth-cookie refresh (via `setAuthCookieOptions`) runs after `await next()`, before Koa flushes the response.
- Cookie writes pass `overwrite: true` and default `domain` to `ctx.hostname` (not `ctx.host`, which may carry a port — invalid in a cookie `Domain`). Attribute defaults (`HttpOnly`, `SameSite=Lax`, `Secure` from `ctx.secure`) are shared with the other ports — see [Middleware ports § The auth cookie](Middleware-ports#the-auth-cookie).
- The former standalone package [koa-cognito-middleware](https://github.com/uhop/koa-cognito-middleware) is a frozen re-export of this module.

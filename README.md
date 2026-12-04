# Shopify SSO for PocketBase

Let customers sign in to your PocketBase application with their Shopify account. PocketBase keeps its access rules, hooks and MFA. One store and one auth collection are supported per application.

## Before you start

You need:

- An existing PocketBase Go application with an auth collection. This guide uses `users`.
- Access to your Shopify store's admin and the [Dev Dashboard](https://dev.shopify.com/dashboard) to create and install an app.
- [Shopify CLI](https://shopify.dev/docs/apps/build/cli-for-apps) installed.
- A public HTTPS address for your PocketBase application, through your hosting or a local tunnel.

The steps below add two sign-in pages to your PocketBase server. Everything runs on the same HTTPS address. Replace the example domains with yours throughout the guide.

Tested with PocketBase `0.43.0` and Go `1.27.4`.

## 1. Prepare your store and URLs

In Shopify admin, open **Settings > Customer accounts** and enable customer accounts with email-code sign-in.

Keep these values ready:

- Store URL: `https://my-store.myshopify.com`. Find the `*.myshopify.com` domain in **Settings > Domains**. Use no path or trailing slash.
- Application URL: `https://my-frontend.example`. Your HTTPS hosting or tunnel must forward to PocketBase.
- Callback URL: `https://my-frontend.example/redirect.html`. Shopify will return customers to this page after sign-in.

You will create the callback page in step 6.

## 2. Create the Shopify app

In the [Dev Dashboard](https://dev.shopify.com/dashboard), open **Apps > Create app > Start from Dev Dashboard**, name the app and create it.

In its version settings, use:

- **App URL**: your application URL from step 1.
- **Embed app in Shopify admin**: unchecked.
- **Scopes**: `customer_read_customers`.
- **Allowed redirection URL(s)**: leave empty. The customer callback is configured in the next step.
- **Use legacy install flow**: unchecked.

Leave the other settings at their defaults and release this initial version.

Open **App settings > Credentials** and save the **Client ID**. No client secret or Admin API token is needed.

Then open **Settings > IP allowlist** and configure an [IP allowlist](https://shopify.dev/docs/apps/build/dev-dashboard/ip-allowlist) (your PocketBase server's static IP address or CIDR range, or your hosting provider's ASN with country restrictions). IP allowlists are managed in the Dev Dashboard rather than `shopify.app.toml`. Although this library uses only the Customer Account API and never calls the Admin API, Shopify requires an IP allowlist for new apps and custom installations on external stores, and blocks new app creation across an organization if existing apps do not have one. Leave **Bulk operations** disabled.

## 3. Configure and install the Shopify app

Keep the Shopify app configuration in the same repository as the PocketBase application that uses this library, ideally in a dedicated subfolder. Commit the generated `shopify.app.toml` so that Shopify URLs and permissions are versioned alongside the application code. Its `client_id` is public and can be committed.

From the root of your PocketBase application repository, create that subfolder and link it to the Shopify app you just created:

```sh
mkdir shopify
cd shopify
shopify app config link
```

In the generated `shopify.app.toml`, set `application_url`, `embedded`, `[access_scopes]` and `[customer_authentication]` with your URLs. Keep the other generated settings, including `client_id`, `[auth]` and `[webhooks]`. The result should look like this:

```toml
client_id = "<your Client ID>"
name = "My App"
application_url = "https://my-frontend.example"
embedded = false

[access_scopes]
scopes = "customer_read_customers"

[auth]
redirect_urls = []

[webhooks]
api_version = "2026-10"

[customer_authentication]
redirect_uris = ["https://my-frontend.example/redirect.html"]
```

`[auth]` and `[webhooks]` are required by the CLI even though this library does not use them, and `shopify app deploy` fails with `[auth]: Required` or `[webhooks]: Required` if either section is missing. `auth.redirect_urls` lists the Admin API OAuth install callbacks. An empty list is valid here. `webhooks.api_version` only sets the payload format of webhook subscriptions, and this app has none, so keep the generated value or use any supported version.

Edit existing entries rather than adding duplicate sections. The callback belongs in [`customer_authentication.redirect_uris`](https://shopify.dev/docs/apps/build/cli-for-apps/app-configuration#customer_authentication), not in `auth.redirect_urls` or the dashboard's installation redirect field.

Publish the configuration from this folder:

```sh
shopify app deploy
```

### Install the app on your store

`shopify app deploy` publishes the configuration. You still need to install the app on your store.

Open the [Dev Dashboard](https://dev.shopify.com/dashboard), then **Apps > your app > Home**.

If the app belongs to your store's organization, use the **Installs** card:

1. Click **Install app** at the top of the card.
2. In the new tab, select the target store.
3. Review the requested permissions and click **Install** to approve them.

If the app belongs to a Partner organization, use the **Distribution** card to install it on the intended merchant's store:

1. Click **Select distribution method**.
2. Select **Custom distribution** and confirm. This choice is permanent.
3. Open **Manage custom install link**.
4. In **Store domain**, enter `my-store.myshopify.com` without `https://`. Use the same store as `SHOPIFY_STORE_URL`; find its Shopify domain in the store admin under **Settings > Domains**. You can also enter `admin.shopify.com/store/my-store`.
5. For a single-store installation, uncheck **Allow multi-store install for one Plus organization**.
6. Click **Generate link**, then copy the installation link.
7. Open the link with the store owner's account, or send it to the owner, then approve the permissions with **Install**.

The **Distribution** card only appears for Partner-owned apps. See Shopify's [distribution and custom installation guide](https://shopify.dev/docs/apps/launch/distribution/select-distribution-method).

After approval, check that the app appears in the store's installed apps.

This integration needs access to customer email addresses. [Shopify grants this access to custom apps](https://shopify.dev/docs/apps/launch/protected-customer-data).

## 4. Set the PocketBase environment variables

Return to your PocketBase application's folder, the one containing `go.mod`.

Set the following variables in the terminal you will use to start PocketBase. Replace the store URL, callback URL and Client ID with the values from steps 1 to 3.

With Bash:

```sh
export SHOPIFY_STORE_URL="https://my-store.myshopify.com"
export SHOPIFY_CUSTOMER_CALLBACK_URL="https://my-frontend.example/redirect.html"
export SHOPIFY_APP_CLIENT_ID="your-client-id"
```

With PowerShell:

```powershell
$env:SHOPIFY_STORE_URL = "https://my-store.myshopify.com"
$env:SHOPIFY_CUSTOMER_CALLBACK_URL = "https://my-frontend.example/redirect.html"
$env:SHOPIFY_APP_CLIENT_ID = "your-client-id"
```

The callback must match the URL deployed in step 3 exactly. For a hosted deployment, set these same variables in your hosting platform. A `.env` file alone is not enough; Go does not load it automatically.

## 5. Add the service to PocketBase

From the folder containing `go.mod`, install the library.

```sh
go get github.com/wonder-partners/shopify-pocketbase-sso
```

Add the service to your application's `OnServe` hook. This complete `main.go` also serves the pages you will create next:

```go
package main

import (
    "context"
    "log"
    "os"

    shopifysso "github.com/wonder-partners/shopify-pocketbase-sso"
    "ganigeorgiev.com/pocketbase/pocketbase"
    "ganigeorgiev.com/pocketbase/pocketbase/apis"
    "ganigeorgiev.com/pocketbase/pocketbase/core"
)

func main() {
    app := pocketbase.New()
    app.OnServe().BindFunc(func(e *core.ServeEvent) error {
        sso, err := shopifysso.New(context.Background(), app, shopifysso.Config{
            StoreURL:       os.Getenv("SHOPIFY_STORE_URL"),
            RedirectURL:    os.Getenv("SHOPIFY_CUSTOMER_CALLBACK_URL"),
            ClientID:       os.Getenv("SHOPIFY_APP_CLIENT_ID"),
            AuthCollection: "users",
        })
        if err != nil {
            return err
        }
        sso.Register(e.Router)
        e.Router.GET("/{path...}", apis.Static(os.DirFS("./pb_public"), false))
        return e.Next()
    })
    if err := app.Start(); err != nil {
        log.Fatal(err)
    }
}
```

The `users` auth collection must exist before this hook runs. If yours has another name, change `AuthCollection` above and `users` in both HTML files below. To allow new customers to sign up, its create rule must allow account creation.

If you already have an `OnServe` hook or frontend routes, merge these additions into your existing setup. Keep a context that lasts for the service's lifetime, as `context.Background()` does here.

## 6. Add the sign-in pages

Create a `pb_public` folder beside `go.mod`, then save the following two files inside it.

The first page checks for an existing Shopify session on load and when the customer returns to the tab, even if a PocketBase session already exists. If the customer needs to sign in, it shows a link. Otherwise, it shows their email after the callback page checks Shopify's response and exchanges the code for a PocketBase session.

### `pb_public/index.html`

```html
<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Sign in</title>
</head>
<body>
  <p id="status" role="status">Checking sign-in...</p>
  <a id="login" hidden>Sign in with Shopify</a>

  <script type="module">
    import PocketBase from 'https://cdn.jsdelivr.net/npm/pocketbase@0.29.0/dist/pocketbase.es.mjs';

    const pb = new PocketBase(location.origin);
    const redirectURL = new URL('/redirect.html', location.origin).href;
    const status = document.getElementById('status');
    const login = document.getElementById('login');
    const skipSilent = sessionStorage.getItem('shopify.skipSilent') === '1';
    sessionStorage.removeItem('shopify.skipSilent');
    let redirecting = false;

    const methods = await pb.collection('users').listAuthMethods();
    const provider = methods.oauth2.providers.find(p => p.name === 'shopify');
    if (!provider) throw new Error('Shopify is not available.');

    login.href = provider.authURL + encodeURIComponent(redirectURL);
    function saveProvider() {
      sessionStorage.setItem('shopify.oauth', JSON.stringify({
        ...provider,
        expires: Date.now() + 5 * 60 * 1000,
      }));
    }
    login.addEventListener('click', saveProvider);

    function checkShopifySession() {
      if (redirecting) return;
      redirecting = true;
      status.textContent = 'Checking sign-in...';
      login.hidden = true;
      saveProvider();
      const url = new URL(login.href);
      url.searchParams.set('prompt', 'none');
      location.replace(url.href);
    }

    document.addEventListener('visibilitychange', () => {
      if (!document.hidden) checkShopifySession();
    });
    window.addEventListener('blur', () => {
      window.addEventListener('focus', checkShopifySession, {once: true});
    });
    window.addEventListener('pageshow', event => {
      if (event.persisted) location.reload();
    });

    // Display the callback result once before checking Shopify again.
    if (!skipSilent) {
      checkShopifySession();
    } else if (pb.authStore.isValid) {
      status.textContent = `Connected as ${pb.authStore.record.email}`;
    } else {
      status.textContent = 'Not signed in.';
      login.hidden = false;
    }
  </script>
</body>
</html>
```

### `pb_public/redirect.html`

```html
<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <meta name="referrer" content="no-referrer">
  <title>Sign-in callback</title>
</head>
<body>
  <a href="/index.html">Return to sign in</a>

  <script type="module">
    import PocketBase from 'https://cdn.jsdelivr.net/npm/pocketbase@0.29.0/dist/pocketbase.es.mjs';

    const pb = new PocketBase(location.origin);
    const redirectURL = new URL('/redirect.html', location.origin).href;
    const params = new URLSearchParams(location.search);
    history.replaceState(null, '', location.pathname);

    const saved = sessionStorage.getItem('shopify.oauth');
    sessionStorage.removeItem('shopify.oauth');
    const provider = JSON.parse(saved || 'null');
    if (!provider || !Number.isFinite(provider.expires) ||
        provider.expires <= Date.now() || provider.state !== params.get('state')) {
      throw new Error('Invalid or expired Shopify callback.');
    }

    const error = params.get('error');
    if (error === 'login_required') {
      pb.authStore.clear();
    } else if (error) {
      throw new Error('Shopify did not authorize sign-in.');
    } else {
      const code = params.get('code');
      if (!code) throw new Error('Missing Shopify code.');

      // Prevent linking Shopify to an account already signed in here.
      pb.authStore.clear();
      await pb.collection('users').authWithOAuth2Code(
        provider.name, code, provider.codeVerifier, redirectURL,
      );
    }

    // Do not repeat the check immediately after this callback.
    sessionStorage.setItem('shopify.skipSilent', '1');
    location.replace('/index.html');
  </script>
</body>
</html>
```

This flow uses `authWithOAuth2Code`. The `authWithOAuth2` popup flow is not supported. For an application with MFA enabled, also handle PocketBase's second-factor challenge.

## 7. Start and test

In your PocketBase application's folder, using the same terminal as step 4, run:

```sh
go mod tidy
go run . serve
```

Keep your hosting or HTTPS tunnel pointing to this server. Open `https://my-frontend.example/index.html` and sign in with a customer account from your Shopify store.

After sign-in, the browser returns to `index.html`, which displays `Connected as` followed by the customer's email. The PocketBase SDK stores the session in `pb.authStore`; the example reads the email from `pb.authStore.record.email` and uses `textContent` to display it safely.

If the customer signs out of Shopify, the next check on page load or return to the tab receives `login_required`, clears the local PocketBase session and displays the sign-in link. The check requires a browser redirect to Shopify and back, without a login form. It does not notify the app instantly or revoke PocketBase tokens already issued on the server.

Customers sign out from Shopify. The application follows the Shopify session on the next check.

If sign-in fails:

- Shopify is unavailable: check the PocketBase logs. The server retries connecting automatically; Shopify stays hidden from `listAuthMethods()` until ready, and direct login requests return HTTP 503.
- HTTP 409: a PocketBase account already uses that email. Accounts are linked by Shopify identity and are not merged by email.
- Invalid callback: check that the Shopify callback, `SHOPIFY_CUSTOMER_CALLBACK_URL` and the page's HTTPS URL match exactly.

Before using these pages in production, add visible error handling. Serve the callback with `Cache-Control: no-store` and `Referrer-Policy: no-referrer`, protect the pages from script injection and do not log codes or tokens. Shopify tokens are neither stored nor sent to the frontend.

If the HTTPS domain changes, update `application_url` and `customer_authentication.redirect_uris` in `shopify.app.toml`, run `shopify app deploy`, update `SHOPIFY_CUSTOMER_CALLBACK_URL` and restart PocketBase.

## Reference and development

The setup above is complete. The [integration reference](docs/integration.md) covers optional configuration, custom hooks, middleware and account management.

To work on this library, run `mise run check`. See the [testing guide](tests/README.md).

## License

MIT. See [LICENSE](LICENSE).

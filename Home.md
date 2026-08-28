<html>
<body>
<!--StartFragment--><html><head></head><body><h1>EPE Church Website — Build, Test &amp; Release Notes</h1>
<h2>Stack</h2>
<ul>
<li>Frontend: Vite + vanilla HTML/CSS/JS (multi-page, see <code>vite.config.js</code> for entry points)</li>
<li>Backend: Vercel Serverless Functions (<code>/api</code> folder)</li>
<li>Payments: Stripe (Embedded Checkout, <code>ui_mode: "embedded_page"</code>)</li>
<li>Auth/DB: Supabase (Auth + Postgres w/ Row Level Security)</li>
<li>Hosting: Vercel, deployed from GitHub</li>
</ul>
<hr>
<h2>Local development</h2>
<ol>
<li><code>cd</code> into the project root (<code>epe-church</code>)</li>
<li><code>vercel dev</code> — starts local server at <code>http://localhost:3000</code>
<ul>
<li>Serves both static pages and <code>/api</code> functions</li>
<li>Reads env vars from <code>.env.local</code></li>
</ul>
</li>
<li>If you add or rename any file in <code>/api</code>, <strong>restart</strong> <code>vercel dev</code> — new routes aren't picked up live.</li>
</ol>
<h3>Pulling env vars locally</h3>
<pre><code>vercel env pull .env.local
</code></pre>
<p>Only pulls variables scoped to the <strong>Development</strong> environment in Vercel's dashboard. Confirm the pulled file actually has a full value (not truncated) before assuming it worked.</p>
<hr>
<h2>Adding a new page</h2>
<p>This project uses Vite's <strong>multi-page build</strong> — every HTML file must be manually registered in <code>vite.config.js</code> under <code>build.rollupOptions.input</code>, or it will 404 <strong>only in production</strong> (works fine in <code>vercel dev</code>, which is what makes this bug easy to miss).</p>
<pre><code class="language-js">input: {
  Home: 'index.html',
  Checkout: 'checkout.html',
  // add every new page here
}
</code></pre>
<p><strong>Filename must match exactly</strong> — a mismatch here breaks the <em>entire</em> build, not just the one page (this took down <code>checkout.html</code> once because of a typo in <code>policy.html</code>'s entry).</p>
<p>Static assets referenced by URL (JS/CSS not processed by Vite) go in <code>public/</code> and are served from the <strong>root path</strong> — <code>public/donate.js</code> → <code>/donate.js</code>, NOT <code>/public/donate.js</code>.</p>
<hr>
<h2>Environment variables checklist</h2>
<p>Vercel scopes each variable to Development / Preview / Production independently. A variable only set for Development will work locally but silently fail (500 errors) once deployed. <strong>Set new variables to "All Environments" unless you have a specific reason not to.</strong></p>
<p>Current variables:</p>

Name | Used by | Notes
-- | -- | --
STRIPE_SECRET_KEY | api/create-checkout-session.js, api/check-session-status.js | Server-side only, never in frontend code. Rotate immediately if ever pasted/committed anywhere.
VITE_SUPABASE_URL | src/authGuard.js, src/login.js | Public, safe in frontend
VITE_SUPABASE_ANON_KEY | same | Public key — real protection is Supabase RLS policies, not this key being secret


<p>Publishable Stripe key (<code>pk_...</code>) is hardcoded directly in <code>donate.js</code> — this is correct/expected, it's meant to be public.</p>
<p><strong>After changing any env var in Vercel's dashboard: redeploy.</strong> Existing deployments don't retroactively pick up changes.</p>
<hr>
<h2>Testing before every deploy</h2>
<ol>
<li>Run through the donate flow locally: pick amount → fund → (optionally) monthly → Continue to give</li>
<li>Use Stripe test card <code>4242 4242 4242 4242</code>, any future expiry, any CVC</li>
<li>Confirm redirect to <code>donate-success.html</code> shows "Gift received" with correct amount/fund</li>
<li>Test an abandoned checkout (start, don't finish) — confirm it shows the "not completed" state, not a false success</li>
<li>Check <code>/api/create-checkout-session</code> returns <code>{ clientSecret: ... }</code> — not an error object — via Network tab</li>
<li>If touching admin dashboard: confirm <code>/admindashboard.html</code> redirects to login when NOT signed in (test in an incognito window)</li>
</ol>
<hr>
<h2>Deploying</h2>
<ul>
<li><code>git push</code> → Vercel auto-deploys (project is connected to GitHub)</li>
<li>Or manually: <code>vercel</code> (preview) / <code>vercel --prod</code> (production)</li>
<li><strong>After deploying, check Vercel Dashboard → Deployments → latest → Build Logs</strong> for a green "Ready" status. A failed build can leave the live site silently serving an <em>older</em> deployment, which looks like "I fixed it but it's still broken."</li>
</ul>
<h3>If something breaks live but not locally</h3>
<p>Check, in this order:</p>
<ol>
<li>Vercel → Deployments → latest → <strong>Runtime Logs</strong> (this has caught every real bug in this project so far — the actual Stripe/Supabase error is always here)</li>
<li>Env var scoping (Production checked?)</li>
<li>Vite multi-page entry list (new/renamed file registered?)</li>
<li>File path casing (<code>api/</code> not <code>API/</code>) — Windows won't warn you locally; Vercel's Linux servers are case-sensitive</li>
</ol>
<hr>
<h2>Known gotchas hit so far (so we don't repeat them)</h2>
<ul>
<li><code>ui_mode: "embedded"</code> was renamed to <code>"embedded_page"</code> by Stripe — API versions can change parameter names without much warning; watch for <code>StripeInvalidRequestError</code> mentioning an unknown/renamed param.</li>
<li><code>automatic_payment_methods</code> is <strong>not</strong> compatible with <code>ui_mode: "embedded_page"</code> — for wallets (Apple/Google Pay) in Embedded Checkout, just use <code>payment_method_types: ["card"]</code>; wallets appear automatically.</li>
<li>Top-level <code>await</code> breaks the build under this project's esbuild target — wrap in an async function instead.</li>
<li>Supabase RLS policies are the <em>real</em> security boundary for the admin dashboard — the <code>authGuard.js</code> redirect is just UX. Always double check a table's SELECT policy isn't accidentally scoped to <code>public</code>.</li>
</ul>
<hr>
<h2>Rollback</h2>
<p>Vercel Dashboard → Deployments → find last known-good deployment → <strong>Promote to Production</strong>. Instant, no redeploy/rebuild needed.</p></body></html><!--EndFragment-->
</body>
</html>
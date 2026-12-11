# Chapter 012: Custom Domains, DNS, and TLS

## Goals

Connect a domain you own to a Render web service or static site, understand DNS records, and troubleshoot verification and certificate issues.

## 1. Names, DNS, and hosting

A domain such as `example.com` is a human-friendly name. DNS records tell browsers where to send requests. Render gives each web service and static site an `onrender.com` hostname; a custom domain gives visitors a branded address.

Only web services and static sites support custom domains. Add the desired domain in the service's **Settings → Custom Domains**, then update DNS at your domain registrar/DNS provider and verify it in Render.

## 2. DNS records

For a subdomain such as `www.example.com`, DNS commonly uses a CNAME pointing to the Render service hostname, for example:

| Name | Type | Target |
|---|---|---|
| `www` | CNAME | `my-site.onrender.com` |

For a root/apex domain such as `example.com`, use the record type your DNS provider supports. Render documents ANAME/ALIAS or CNAME flattening where available; otherwise its general guidance provides an A-record option. Follow the exact current instructions Render displays for your service and DNS provider.

Remove conflicting records. Render specifically warns that AAAA records can cause unexpected results because its custom-domain setup uses IPv4. DNS updates can take time to propagate.

## 3. Verification and TLS

After DNS points to Render, return to the service's Custom Domains page and verify the domain. Render issues and renews managed TLS certificates for custom domains, and redirects HTTP requests to HTTPS. You do not normally install a certificate yourself.

A safe checklist:
1. Add domain in Render.
2. Copy the DNS target shown by Render.
3. Configure the record at the correct DNS provider.
4. Remove conflicting records and wait for propagation.
5. Verify in Render.
6. Test both the root and `www` variants if you use both.

Adding one variant can cause Render to add and redirect the other; review the dashboard behavior before configuring DNS.

## 4. Troubleshooting

- **Verification pending:** query DNS, confirm the record name and target, then allow propagation time.
- **Old site appears:** inspect authoritative DNS and remove stale conflicting records.
- **Certificate not issued:** ensure domain verification succeeds and check supported CAA records if the domain uses them.
- **502 immediately after verification:** routing can take a little time to update; check the service is healthy too.
- **Root domain works but www does not:** add and verify both records/aliases according to the dashboard.
- **Cloudflare proxy complicates verification:** follow Render's provider-specific guide, which may require DNS-only mode during initial verification.

Never change a production domain's DNS without recording the current values and planning a rollback.

## Exercises (answers included)

1. Where do you add a custom domain? **Answer:** on the Render web service or static site's Settings page.
2. What does a CNAME for `www` point to? **Answer:** the Render service's hostname, such as `my-site.onrender.com`.
3. Do you need to manually renew Render-managed TLS? **Answer:** no; Render automatically issues and renews certificates.
4. Domain verification is pending. What should you inspect first? **Answer:** the DNS record name, type, target, conflicting records, and propagation.

## Challenge: plan a domain cutover

You own `learn.example.org` and want it to serve a static site. Write a safe sequence. **Sample answer:** add `learn.example.org` in Render; copy its displayed target; create a CNAME at the DNS provider; remove conflicting records; wait for propagation; verify; test HTTPS and a known page; keep a record of old DNS values until confirmed.

## Key takeaways

- Render custom domains attach to web services and static sites.
- DNS points a domain to the service; verification confirms that setup.
- Render manages TLS and HTTP-to-HTTPS redirects.
- Provider-specific DNS details matter; use the current dashboard instructions.

## Further reading

- [Render: Custom Domains](https://render.com/docs/custom-domains)
- [Render: DNS Provider Configuration](https://render.com/docs/configure-other-dns)
- [Render: Managed TLS Certificates](https://render.com/docs/tls)

**Next:** [Static Sites and the Global CDN](013-static-sites-and-global-cdn.md).


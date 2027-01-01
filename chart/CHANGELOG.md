# Changelog

## Unreleased

* The base image is built on **Alpine 3.25.1**, where it was 3.25.0. The
  image's `/etc/alpine-release` and `/etc/os-release`, which scanners read,
  name Alpine 3.25.1. NGINX stays 1.30.9. No security fix comes with it; a
  site's image does not need a rebuild for it.

### Project and CI

* hadolint 2.18.0 checks the Dockerfiles, and the workflow that validates
  the Renovate configuration runs Renovate 45.57.0.

## 0.3.7

* **NGINX 1.30.9** in the base image, where it was 1.30.8. It fixes six
  vulnerabilities: a use-after-free when discarding a request body
  (CVE-2026-137663), a segmentation fault in TLS 1.3 keepalive connections
  (CVE-2026-141128), a buffer overflow with `underscores_in_headers`
  (CVE-2026-141132), a memory disclosure through `$document_root`
  (CVE-2026-141133), a use-after-free in HTTP/3 with OCSP (CVE-2026-141135)
  and a buffer overflow in `ngx_http_mp4_module` (CVE-2026-141138). A site's
  image has to be rebuilt on this version to run it; rebuilding is
  recommended.

## 0.3.6

* **Lifecycle hooks and the grace period.** `lifecycle` is the container's
  `lifecycle`, and `terminationGracePeriodSeconds` the pod's. Both are empty
  by default, which renders the Deployment as before. A preStop hook with
  the `sleep` action (`lifecycle.preStop.sleep.seconds`, Kubernetes 1.30 or
  later) keeps NGINX serving while a terminated pod leaves the Service's
  endpoints, so a rollout or a node drain fails fewer requests at the
  ingress controller; the README's section Graceful shutdown describes it
  and how to size the sleep and the grace period.

* No change to what the base image is built from: NGINX stays 1.30.8. The
  base image is built anew from the same sources; a site's image does not
  need a rebuild for it.

## 0.3.5

* The base image is built on **Alpine 3.25**, where it was 3.24. NGINX and
  the static musl 1.2.6, zlib 1.4 and PCRE2 10.49 it is linked with stay at
  the same versions, now compiled with Alpine 3.25's toolchain. The image's
  `/etc/alpine-release`, `/etc/os-release` and package entries, which
  scanners read, name Alpine 3.25 and musl 1.2.6-r7 (1.2.6-r3 before). No
  security fix comes with it; a site's image does not need a rebuild for it.

### Project and CI

* The release workflow pushes through a local registry 3.1.3 (3.1.2 before);
  the workflows' actions are updated.

## 0.3.4

* No change to the chart or to what the base image is built from: NGINX
  stays 1.30.8. The base image is built anew from the same sources.

### Project and CI

* Releases are signed and verified with cosign 3.1.6.
* The workflows' actions and Renovate are updated; when NGINX moves, the
  pin-checksums workflow writes the changelog line on Renovate's pull
  request (ioanalytica/renovate-config 1.2.0).

## 0.3.3

* **NGINX 1.30.8** in the base image, where it was 1.30.7. The release
  fixes one security issue, excessive CPU usage with `ssl_early_data`
  (CVE-2026-132779), and a CPU hog with TLS connections to backends. Both
  are in code the base image is built without: TLS and the modules that
  proxy. A site's image has to be rebuilt on this version to run it.

## 0.3.2

* **NGINX 1.30.7** in the base image, where it was 1.30.6. The release
  fixes nine security issues
  ([advisories](https://nginx.org/en/security_advisories.html)). Seven are
  in modules the base image is built without: TLS, HTTP/2, HTTP/3, mail and
  stream. Two are in code it contains: a buffer overflow when `alias` is
  used with `try_files` (CVE-2026-125283), and a use-after-free in the
  resolver (CVE-2026-123634). The base image's own configuration uses
  neither `try_files` nor a resolver; a site's configuration may. A site's
  image has to be rebuilt on this version to get the fixes.

## 0.3.1

* **The base image's placeholder page is no longer a file of the site.** It
  was `/var/www/html/index.html`, which a site's image without an
  `index.html` of its own did not replace, so the site answered
  `/index.html` with the placeholder. The document root is now empty; `/`
  shows the placeholder while the site has no start page. A site that
  routes `/` in its own configuration replaces `01-common.conf`: its own
  `location = /` now fails the configuration check as a duplicate, and its
  `location /` is no longer asked for `/` itself.

* **Artifact Hub no longer lists the chart versions 0.1.x**, whose default
  image is in a private registry.

## 0.3.0

* **A base image.** The project builds its own NGINX image,
  `ghcr.io/ioanalytica/nginx-static`, for a site's image to build on: NGINX's
  stable release (1.30.6) from source, without TLS, HTTP/2 and the modules
  that proxy, as one static binary in an image with no shell and no OpenSSL.
  About 2 MB, for `linux/amd64` and `linux/arm64`; it runs as a non-root user
  on a read-only root filesystem. "The image" in the chart's README says how
  a site's image is built on it.

* **The default image is the base image**, at the chart's version, where it
  was a placeholder. An empty `image.tag` means the chart's version;
  `appVersion` names the NGINX of the base image. A release that names its
  image and tag is not affected.

* **`extraVolumes` and `extraVolumeMounts`**, for a volume at `/tmp` under a
  read-only root filesystem, or any other.

* **Values schema.** The chart has a `values.schema.json`: Helm checks the
  values of every install, upgrade, template and lint against it, and
  Artifact Hub shows it as the values reference. It refuses a switch
  (`*.enabled`) given as text, a malformed entry of `ingress.hosts`, and an
  `ingress.className` or `resourcesPreset` outside the listed ones; keys it
  does not list are left to the chart. See "Upgrading" in the chart's README.

* **Signed releases.** A release signs the base image and the chart with
  Sigstore cosign, keyless, and sets their tags in the registry only once the
  signatures are in place. The image carries an SBOM and provenance. "Verify
  a release" in the README has the commands.

* **The Ingress names the Service's port by its name.** A `service.port`
  given with `--set` rendered an Ingress backend without a port, which the
  API server refuses. The backend now refers to the port `http`.

* **One `annotations` map on the Service.** A key set in both
  `commonAnnotations` and `service.annotations` was rendered twice, which a
  strict YAML parser such as the one of Flux refuses. The two are merged, and
  `service.annotations` wins.

* **A probe with two handlers, or with none, is refused.** A release that
  gives a probe another kind of handler keeps the chart's default one beside
  it unless it sets that one to `null`, and the startup probe has no handler
  until it is given one. The chart now fails to render such a probe and names
  the value, where the API server refused the Deployment.

* Every value is documented in `values.yaml`, and the chart's README covers
  the image the chart expects, the three ingress classes, the redirect and
  the security context.

* A new page, "Try it locally", runs the chart in a throwaway k3d cluster.

### Project and CI

* The repository has one branch, `main`; the chart lives in `chart/`, the
  example values in `examples/sites/`.
* Release tags carry no `v` any more: the tag is the chart version.
* Tests for the templates, the schema, the image, the workflows and the
  release scripts, and the page "Try it locally" end to end in k3d.
* A daily scan of the base image for known vulnerabilities.
* A documentation site, built from the READMEs.
* The repository is registered on Artifact Hub; its metadata names the ID.

## 0.2.2

* Annotation propagation on the Traefik-path redirect resources. The
  chart-emitted `Middleware`, `IngressRoute`, and `Certificate` now
  carry `metadata.annotations` populated from `ingress.commonAnnotations
  + redirect.annotations` (same convention the primary Ingress already
  followed). This closes a gap from 0.2.0 where commonAnnotations were
  only applied to the primary Ingress and silently dropped on the
  traefik-path resources.

* New helper `nginx-static.redirect.traefikAnnotations` makes the merge
  reusable across all three traefik-path templates.

## 0.2.1

* **Retired** the chart-default
  `nginx.ingress.kubernetes.io/server-snippet` (dot-ban + PHP-ban +
  WP-scan-ban). The snippet was only effective when served by
  ingress-nginx and silently ignored by Traefik. The equivalent
  protection is now expected to live in the site image's nginx
  configuration (typically `custom.d/02-userconfig.conf`), where it
  runs regardless of which ingress controller fronts the pod and works
  identically across `nginx`, `nginx-traefik`, and `traefik` classes.

* `ingress.commonAnnotations` is empty by default. Set it explicitly to
  apply extra annotations across all chart-emitted resources (primary
  Ingress + traefik-path Middleware/IngressRoute/Certificate when
  redirect is enabled).

* No template changes — purely a values default flip. Existing users
  who already set `commonAnnotations` explicitly are unaffected.

## 0.2.0

* **First-class Traefik support**. `ingress.className` is now a
  required, validated field with three allowed values:
  - `nginx` — served by ingress-nginx (or rke2-ingress-nginx). Legacy
    path. nginx-style annotations interpreted natively.
  - `nginx-traefik` — served by Traefik's `kubernetesIngressNGINX`
    bridge provider. Same `kind:Ingress` manifest, swap controllers
    without touching annotations. The bridge translates most
    nginx-style annotations (proxy-body-size, whitelist-source-range,
    auth-url, backend-protocol, cors-*, …) into Traefik's internal
    middleware chain.
  - `traefik` — served by Traefik's native `kubernetesIngress`
    provider. nginx-style annotations on the primary Ingress are
    silently ignored AND stripped by the
    `nginx-static.ingress.primaryAnnotations` helper. Steady state
    after the nginx → Traefik migration.

* **Optional redirect resource** via the existing `redirect:` values
  block, rendered per `ingress.className`:
  - `nginx`: one `kind:Ingress` with
    `nginx.ingress.kubernetes.io/permanent-redirect`. Cert managed by
    cert-manager ingress-shim. Path is **not** preserved (annotation
    limitation).
  - `nginx-traefik` / `traefik`: one `kind:Middleware` (RedirectRegex
    with capture group → path-preserving 308) +
    `kind:IngressRoute` matching all `redirect.hosts`, plus a
    free-standing `kind:Certificate` if
    `redirect.annotations["cert-manager.io/cluster-issuer"]` is set
    (cert-manager's ingress-shim doesn't watch IngressRoute).

* The redirect block accepts any list of source hostnames (vanity
  domains, backup TLDs, www variants) collapsed into a single TLS list,
  so cert-manager issues one SAN cert covering them all.

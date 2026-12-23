<!-- This skills bundle has been generated using 'A-Skills' (https://github.com/a-mcorp/a-skills). -->
# Vulnerability Conventions

- Report the findings of a security sweep in a table: `Component | Pinned version | Location | CVE ID | Severity (CVSS) | Fixed in | Action`.
- State the date of the check and the sources used.
- State whether each vulnerable component is referenced in the codebase (e.g. the images it builds) or in CI/CD (e.g. the pipelines' container runtimes, scanners and tools).
- Never invent CVE IDs, CVSS scores or fixed versions. Discard CVEs that cannot be verified.
- Give the report in the chat by default. Never store it in a repository, a private one included, as a private repository may become public; record it elsewhere only where the Operator decides.
- Perform read-only lookups only: never push images, and never change the settings of a registry or a scanner.
- Use the pipeline's scanners (e.g. SAST, SBOM) as the primary input.
- Before analysing, build an inventory of every pinned version, with the file and line that sets it: the container images the pipelines run in, scanner images, CLI tools and application images. Keep it as a working list; report only the findings.
- Pin every image, binary and package to a version; never use `latest` or an empty version. Prefer sources that keep their old versions available. Where a package's source does not, and cannot be replaced, leave its version open and state the reason in a comment; images and binaries take no such exception.
- Pin container images as `tag@sha256:digest`: one value, in which the digest fixes the image and the tag shows where it came from. Where a tool or a resource accepts only one of the two, derive the form it needs from the pinned value (e.g. with a wrapper script), or pin the digest with the tag in a comment next to it.
- Give every version input exactly one reference comment, where the version is defined rather than where it is passed on, that points to its pinned version: the registry's tag page filtered to that tag or, where no such page exists, the release page of that exact version; an empty version points to the releases page. Confirm that the tag or release exists before writing the reference, and update the reference together with the version.
- Pin third-party pipeline components referenced by a tag (e.g. actions) by their full commit SHA instead, with the tag in a comment next to it.
- Build images on the slim releases of their base images, and install the needed packages on top. Use a full image only where a needed package cannot be installed on the slim one, and document the reason.
- Install on a slim image every tool that the steps running in it rely on, as some steps fall back silently to a reduced behaviour without them.
- Fix findings of high severity and above immediately, and the others in a timely manner, the easiest first.
- Apply an update without compatibility risks at once. Test an update that may break a build or a deployment (e.g. of a runtime) before applying it, and suppress the finding until then.
- Choose the lowest version that fixes the CVE and stays compatible with the use case.
- Update a digest and its tag together, and record the reason with the CVE ID.
- Flag licence changes between versions, not only CVEs.
- Give every ignored or suppressed CVE a comment with the CVE ID, the reason and the date of its next review.

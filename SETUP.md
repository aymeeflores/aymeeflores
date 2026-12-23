# Midnight Architect × Cyber Arcade
Personal GitHub profile for **aymeeflores**

## Safest way to install
This package is designed for the existing public special profile repository:
https://github.com/aymeeflores/aymeeflores.

1. Extract this ZIP. The hidden `.github` directory must be included.
2. Clone your existing profile repository with GitHub Desktop or Git:
   `git clone https://github.com/aymeeflores/aymeeflores.git`
3. In the cloned repository, create a review branch named `profile/midnight-architect` (GitHub Desktop: Branch → New branch). Or use `git switch -c profile/midnight-architect`.
4. Copy **README.md**, **assets/**, **profile-3d-contrib/**, and **.github/** from the extracted package into the root of the cloned repository. Replace only README.md. Don't delete your existing diagram or other files.
5. Review the changed files, commit the changes and publish the branch. Open a draft pull request targeting main. The current profile stays unchanged.
6. Open the branch's README on GitHub and review the design, links, color palette and wording. Once you're happy, mark the PR ready and merge it.

## Contribution city
The initial SVG is labeled as an illustration and awaits its first successful generation; it is not activity data. The workflow runs after the configuration/workflow is pushed to the review branch and again after the changes merge to main, then daily. You can manually run it via **Actions → Refresh Midnight Contribution City → Run workflow** after it exists on the default branch. The workflow modifies only its generated city SVG and uses the repository-scoped GitHub Actions token. It pins both actions to specific verified releases; no personal access token or private repository access is needed.

If the workflow fails, check that repository Actions are enabled and that its GITHUB_TOKEN can write repository contents. Review the job log instead of supplying an unrestricted PAT. If a branch protection policy prevents it from committing, follow that policy rather than weakening it. GitHub may pause scheduled workflows on inactive public repositories; run manually if needed.

The custom graph reflects the GitHub activity visible to the workflow. Anonymous private-contribution totals may be included if you already show them on your public GitHub profile; the workflow does not use a broader token.

## Story reel
GitReel is a hosted public-data service, linked inline in the README. We use five chapters (leaving out commit-time habits), with its summary as the reduced-motion poster. GitReel can skip a chapter if there isn't enough data. The service may be cached or temporarily unavailable. It doesn't require a token or credentials from you.

## Profile bio (optional)
In your public GitHub profile, select Edit profile and paste this into the Bio field:
`Product engineering · Enterprise CRM · AI & automation | Certified Scrum Master | Building at the intersection of technology and business.`

## Design
Both original SVG banners include a reduced-motion setting, solid readable backgrounds, and alt text. The footer is deliberately tucked under an expandable After hours section, keeping the profile professional by default. No private company names, project code, internal links, or confidential metrics are included.

## Upstream tools
- https://github.com/yoshi389111/github-profile-3d-contrib
- https://github.com/parvez/gitreel

The package intentionally leaves the existing repository's history and unrelated files alone. SETUP.md is for your convenience and does not have to be uploaded.

# Answer 11: Release and rollout

**Question.** How is the product released and rolled out? We assume: built and tested in GitHub Actions, run as a Docker image with Docker Compose, a preview using a stand-in sign-in provider with no password, staging using Microsoft Entra ID, and the two features shipped together in the order record then review, with no feature flags or phased rollout. Is that right?

**Answer.** Yes. GitHub Actions builds and tests; Docker image run with Docker Compose; preview with stand-in sign-in, staging with Entra ID; no feature flags or phased rollout.

**Answered by.** the autopilot policy (no person read it)

## Facts

- release.pipeline: GitHub Actions
- release.runtime: Docker image, Docker Compose
- release.rollout: all at once, no feature flags

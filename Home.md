<html>
<body>
<!--StartFragment--><html><head></head><body><h1><span>ChopChop.ai Engineering Wiki</span></h1><p><span>Welcome to the engineering knowledge base for ChopChop.ai.</span></p><p><span>This Wiki documents the project's architecture, engineering standards, development workflow, testing strategy and release process.</span></p><h2><span>1. Project Overview</span></h2><p><span>ChopChop.ai is a video-content creation application intended to help creators identify engaging video moments, generate hooks, create subtitles and export short-form videos.</span></p><p><span>The repository contains React/TypeScript frontend code, Python application and media-processing code, Gemini AI integration and YouTube-related functionality.</span></p><p><strong><span>Important:</span></strong><span> The canonical application architecture and frontend/backend integration boundaries are still under investigation. Documentation must reflect verified implementation, not intended functionality.</span></p><h2><span>2. Repository and Branch Workflow</span></h2>
Branch | Purpose
-- | --
main | Development branch synchronized with Google AI Studio
production | Release integration branch

<h2><span>5. Security Principles</span></h2><ul><li><p><span>Never commit API keys, passwords or access tokens.</span></p></li><li><p><span>Keep secret scanning and push protection enabled.</span></p></li><li><p><span>Never introduce authentication bypasses.</span></p></li><li><p><span>Validate user input and AI-generated output.</span></p></li><li><p><span>Do not expose credentials in logs or generated artifacts.</span></p></li><li><p><span>Do not deploy or modify production infrastructure without approval.</span></p></li></ul><h2><span>6. Testing and Quality</span></h2><p><span>All engineering changes should include appropriate verification evidence.</span></p><p><span>Testing must cover successful behavior, failure handling, security boundaries and regression scenarios.</span></p><p><span>Never claim that a test passed without actual execution evidence.</span></p><p><span>The GitHub Actions quality gate is planned but has not yet been established.</span></p><h2><span>7. Release Principles</span></h2><ol start="1"><li><p><span>Develop and synchronize through </span><code><span>main</span></code><span>.</span></p></li><li><p><span>Validate changes through automated checks.</span></p></li><li><p><span>Review the proposed release through a pull request.</span></p></li><li><p><span>Merge into </span><code><span>production</span></code><span> only after required checks and reviews are satisfied.</span></p></li><li><p><span>Do not bypass production protection.</span></p></li></ol><h2><span>8. Documentation Policy</span></h2><p><span>Keep this Wiki focused on architecture, engineering knowledge and operational guidance.</span></p><p><span>Keep implementation requirements in GitHub Issues, actual code in the repository, and detailed agent instructions in their dedicated files.</span></p><p><span>Update documentation when verified implementation or engineering decisions change.</span></p><div><hr></div><p><em><span>ChopChop.ai Engineering Wiki — maintained alongside the project.</span></em></p></body></html><!--EndFragment-->
</body>
</html># ChopChop.ai Engineering Wiki

Welcome to the engineering knowledge base for ChopChop.ai.

This Wiki documents the project's architecture, engineering standards, development workflow, testing strategy and release process.

## 1. Project Overview

ChopChop.ai is a video-content creation application intended to help creators identify engaging video moments, generate hooks, create subtitles and export short-form videos.

The repository contains React/TypeScript frontend code, Python application and media-processing code, Gemini AI integration and YouTube-related functionality.

**Important:** The canonical application architecture and frontend/backend integration boundaries are still under investigation. Documentation must reflect verified implementation, not intended functionality.

## 2. Repository and Branch Workflow

| Branch | Purpose |
|---|---|
| `main` | Development branch synchronized with Google AI Studio |
| `production` | Release integration branch |

Production changes must go through a pull request targeting `production`.

The production branch is protected by an active GitHub ruleset. Merge commits are the only permitted merge method.

## 3. Engineering Priorities

Current engineering backlog:

- Authentication and identity security
- Gemini credential and BYOK security
- Real media-processing integration
- Transcript-grounded AI hook generation
- Architecture clarification
- YouTube request reliability
- Source-aligned subtitles
- Automated testing and CI
- Media output validation
- Development governance

Track implementation progress in the [[GitHub Issues](https://github.com/amancslab/ChopChop-ai/issues)](https://github.com/amancslab/ChopChop-ai/issues).

## 4. Engineering Documentation

| Resource | Purpose |
|---|---|
| [[README](https://github.com/amancslab/ChopChop-ai/blob/main/README.md)](https://github.com/amancslab/ChopChop-ai/blob/main/README.md) | Project introduction and setup |
| [[Agent instructions](https://github.com/amancslab/ChopChop-ai/blob/main/engineering/AGENT_INSTRUCTIONS.md)](https://github.com/amancslab/ChopChop-ai/blob/main/engineering/AGENT_INSTRUCTIONS.md) | Detailed engineering and agent safety rules |
| [[Copilot instructions](https://github.com/amancslab/ChopChop-ai/blob/main/.github/copilot-instructions.md)](https://github.com/amancslab/ChopChop-ai/blob/main/.github/copilot-instructions.md) | GitHub Copilot repository guidance |
| [[Pull request template](https://github.com/amancslab/ChopChop-ai/blob/main/.github/pull_request_template.md)](https://github.com/amancslab/ChopChop-ai/blob/main/.github/pull_request_template.md) | Pull request documentation requirements |

## 5. Security Principles

- Never commit API keys, passwords or access tokens.
- Keep secret scanning and push protection enabled.
- Never introduce authentication bypasses.
- Validate user input and AI-generated output.
- Do not expose credentials in logs or generated artifacts.
- Do not deploy or modify production infrastructure without approval.

## 6. Testing and Quality

All engineering changes should include appropriate verification evidence.

Testing must cover successful behavior, failure handling, security boundaries and regression scenarios.

Never claim that a test passed without actual execution evidence.

The GitHub Actions quality gate is planned but has not yet been established.

## 7. Release Principles

1. Develop and synchronize through `main`.
2. Validate changes through automated checks.
3. Review the proposed release through a pull request.
4. Merge into `production` only after required checks and reviews are satisfied.
5. Do not bypass production protection.

## 8. Documentation Policy

Keep this Wiki focused on architecture, engineering knowledge and operational guidance.

Keep implementation requirements in GitHub Issues, actual code in the repository, and detailed agent instructions in their dedicated files.

Update documentation when verified implementation or engineering decisions change.

---

*ChopChop.ai Engineering Wiki — maintained alongside the project.*
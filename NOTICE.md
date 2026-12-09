# Operanda — licensing notice

> **Publication status:** This is the existing development-repository notice for the Operanda 0.1.16 release candidate. Verification against the final distributed artifacts and dependency inventory is pending. Third-party components retain their own licenses.

Operanda is developed by CortexSuite Yazilim Ve Yapay Zeka Teknolojileri Limited Şirketi.

## Operanda's own code

CortexSuite-owned code in this repository, from the version that adds this notice onwards, is licensed under
the [Elastic License 2.0](LICENSE) (SPDX `Elastic-2.0`), unless a file or a release expressly states another
license. Elastic License 2.0 is source-available, not an OSI open-source license. The product's licensing policy is included with the source distribution.

Earlier revisions of this repository carried no license file. Nothing in this notice revokes rights validly
granted under the license that applied to an earlier copy of any component.

## Code reused from Cortex Suite repositories

| File | Origin | Declared license at origin revision | Now |
|---|---|---|---|
| `frontend/src/vendor/transcript-virtualizer.ts` | `Cortex-Suite-Team/cortex-chat-widget` `5fbe89d`, `src/transcript-virtualizer.ts` | LICENSE: ELv2 (package.json said MIT) | ELv2; repository aligned in `840e412` |
| `frontend/src/chat-cache.ts` (adapted) | `Cortex-Suite-Team/cortex-sdk-ui` `2c924d7`, `src/transcript-persistence.ts` | LICENSE: MPL-2.0 (package.json said MIT) | ELv2; repository relicensed in `9ab8c22` |

The OWNER standardized both Cortex repositories on ELv2 (operanda#5, 2026-12-03). The historical licenses are
kept for provenance in the source distribution under `frontend/src/vendor/` and in [docs/FRONTEND_THIRD_PARTY_NOTICES.md](docs/FRONTEND_THIRD_PARTY_NOTICES.md).
Anyone who received `cortex-sdk-ui` at `2c924d7` under MPL-2.0 keeps those rights for that copy.

## Third-party components

Third-party components keep their own licenses; their notices must be preserved in redistributions.

- Frontend (npm, exact lockfile tree): [docs/FRONTEND_THIRD_PARTY_NOTICES.md](docs/FRONTEND_THIRD_PARTY_NOTICES.md).
- Python (exact `requirements.lock`): [docs/PYTHON_THIRD_PARTY_LICENSES.md](docs/PYTHON_THIRD_PARTY_LICENSES.md).
- Container base images (python, node build stage, postgres, rabbitmq, redis, nginx) are distributed by their
  upstream projects under their own licenses; release images built from this repository include the python base.

No trademark rights are granted.

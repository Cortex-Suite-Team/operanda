# Python third-party licenses

**Documented residual risk (OWNER exception for 0.1.17):** `psycopg-binary` 3.3.9 declares `LGPL-3.0-only`; its upstream package license and notices are retained unchanged. Its wheel also bundles 14 native libraries. Their individual licenses, corresponding sources, and notice obligations have not been confirmed here. The package license does not establish coverage for those libraries, and this inventory does not claim their obligations are complete. The OWNER explicitly excluded this specific unresolved item from the internal release gate in [Issue #25](https://github.com/TimurKady/operanda/issues/25#issuecomment-7581059065). This is a documented exception and residual risk, not a compliance finding.

Generated from the installed package metadata of the exact `requirements.lock` environment in the release image (`python:3.12.12-slim` base, Issue #6). Metadata summary; license files shipped inside each installed distribution (`site-packages/*.dist-info/`) are preserved in the image. LGPL components (psycopg, psycopg-binary, python-crontab) are used unmodified as separately installed, replaceable Python packages. The upstream `psycopg-binary` wheel is retained without stripping its bundled license or notice files.

| Package | Version | License (from installed package metadata) |
|---|---|---|
| amqp | 5.4.2 | BSD License |
| asgiref | 3.13.0 | BSD-3-Clause |
| attrs | 26.1.0 | MIT |
| billiard | 4.3.2 | BSD License |
| celery | 5.7.0 | BSD-3-Clause |
| certifi | 2026.11.20 | Mozilla Public License 2.0 (MPL 2.0) |
| cffi | 2.1.1 | MIT-0 |
| channels | 4.3.2 | BSD License |
| channels_redis | 4.3.0 | BSD |
| charset-normalizer | 3.5.3 | MIT |
| click | 8.5.1 | BSD-3-Clause |
| click-didyoumean | 0.3.1 | MIT License |
| click-plugins | 1.1.1.2 | BSD License |
| click-repl | 0.4.1 | MIT |
| cron-descriptor | 1.4.5 | MIT License |
| croniter | 6.0.0 | MIT License |
| cryptography | 51.0.0 | Apache-2.0 OR BSD-3-Clause |
| Django | 5.2.20 | BSD-3-Clause |
| django-allauth | 65.23.0 | MIT |
| django-celery-beat | 2.9.0 | BSD License |
| django_celery_results | 2.6.0 | BSD License |
| django-fast-treenode | 3.2.10 | MIT License |
| django-timezone-field | 7.2.2 | BSD License |
| django-unfold | 0.110.0 | MIT |
| djangorestframework | 3.18.3 | BSD-3-Clause |
| djangorestframework-api-key | 3.1.0 | MIT |
| drf-spectacular | 0.30.0 | BSD-3-Clause |
| et_xmlfile | 2.0.0 | MIT License |
| h11 | 0.16.0 | MIT License |
| idna | 3.20 | BSD-3-Clause |
| inflection | 0.5.1 | MIT License |
| jsonschema | 4.26.0 | MIT |
| jsonschema-specifications | 2025.9.1 | MIT |
| kombu | 5.7.0 | BSD-3-Clause |
| Markdown | 3.11.4 | BSD-3-Clause |
| msgpack | 1.2.4 | Apache-2.0 |
| oauthlib | 4.0.1 | BSD-3-Clause |
| openpyxl | 3.1.5 | MIT License |
| packaging | 26.4 | Apache-2.0 OR BSD-2-Clause |
| pillow | 13.0.0 | MIT-CMU |
| piicrypt | 1.0.0 | Elastic License 2.0; the OWNER authorized distribution as part of Operanda. The license is included with the installed distribution. |
| prompt_toolkit | 3.0.53 | BSD License |
| psycopg | 3.3.9 | LGPL-3.0-only |
| psycopg-binary | 3.3.9 | LGPL-3.0-only |
| pycparser | 3.12 | BSD-3-Clause |
| PyJWT | 2.15.1 | MIT |
| python-crontab | 3.4.0 | LGPLv3 |
| python-dateutil | 2.9.0.post0 | BSD License; Apache Software License |
| python-jsonlogic | 0.2.0 | MIT |
| pytz | 2026.6 | MIT License |
| PyYAML | 6.0.4 | MIT License |
| redis | 8.2.0 | MIT |
| referencing | 0.37.0 | MIT |
| requests | 2.34.2 | Apache Software License |
| rpds-py | 2026.9.1 | MIT |
| simplejson | 3.20.2 | MIT License; Academic Free License (AFL) |
| six | 1.17.0 | MIT License |
| sqlparse | 0.6.1 | BSD License |
| transitions | 0.9.3 | MIT License |
| typing_extensions | 4.16.0 | PSF-2.0 |
| tzdata | 2026.6 | Apache-2.0 |
| tzlocal | 5.4.5 | MIT |
| uritemplate | 4.2.0 | BSD 3-Clause OR Apache-2.0 |
| urllib3 | 2.8.0 | MIT |
| uvicorn | 0.41.0 | BSD-3-Clause |
| vine | 5.1.0 | BSD License |
| wcwidth | 0.9.5 | MIT License |
| websockets | 16.0 | BSD-3-Clause |

# Cookbook installation audit register

**Scope:** all repositories in docs/repository-manifest.json (93 entries at the audit baseline).
**Status:** contract published; repository-by-repository verification and remediation remain in progress.

## Acceptance

Use [the installation contract](cookbook-installation-contract.md). A prerequisites heading or a package install command alone is not a pass. A pass requires complete platform/version/dependency inventory, reproducible installation, safe automation, runtime verification, expected output, cleanup, and evidence tied to an exact commit/environment.

## Repository register

| Repository | Initial README scan | Installation status | Evidence / next action |
|---|---|---|---|
| [postgis-cookbook](https://github.com/ZQM-Computing/postgis-cookbook) | README blob 28ab9e71b36bf8be1762071f133d674f936d0e43; Compose demo PostgreSQL 16/PostGIS 3.4, loopback bind and disposable trust auth; synthetic SQL runner and CI evidence described. Destructive volume reset must remain explicit. | Installation guide added and linked; no independent clean-machine install performed | Inspect compose image/volume/ports before start; never expose or reuse demo trust DB; destructive reset requires exact volume confirmation. |
| [duckdb-spatial-cookbook](https://github.com/ZQM-Computing/duckdb-spatial-cookbook) | README blob c6f265da25e675eeecde4b712ff7d81149cf9bdc; Python 3.12/DuckDB 1.5.6 pinned; runner and expected SQL checks; pytest optional; H3 extension loads from network at runtime. | Installation guide added and linked; clean install not executed in this audit | Use isolated venv; verify extension provenance/network requirement separately; no assumption of offline extension availability. |
| [geopandas-cookbook](https://github.com/ZQM-Computing/geopandas-cookbook) | README blob d1703035db98ecfaecdcad06c535843718baf766; Python 3.11+, core pyproject dependencies and optional postgis/interactive extras; native GDAL/PROJ/GEOS compatibility remains OS-specific. | Installation guide added and linked; clean install not executed in this audit | Verify clean install on Linux/Windows/macOS and optional extras separately; ensure compatible native geospatial stack. |
| [pgrouting-cookbook](https://github.com/ZQM-Computing/pgrouting-cookbook) | README blob f5ebfe2ce8eb09204acef992b5a0f05c0c59b373; Compose PostgreSQL 15/PostGIS 3.5/pgRouting 3.7.3 and psql SQL demo; credentials stored in Compose and must remain disposable; pytest optional. | Installation guide added and linked; no service started in this audit | Review compose secrets/ports/volumes; only local disposable DB; never use shared DB or destructive volume cleanup without explicit confirmation. |
| [h3-cookbook](https://github.com/ZQM-Computing/h3-cookbook) | README blob 02ada920bdc77c8e7667d9b5a180dbf9370c0911; Python 3.11+ project install includes h3, duckdb, matplotlib, numpy, pandas; DuckDB H3 community extension loads at runtime. | Installation guide added and linked; no independent clean install | Verify package extras and network extension separately; synthetic fixtures only. |
| [grass-cookbook](https://github.com/ZQM-Computing/grass-cookbook) | README blob e9f2aaa18b611b9578a22b469813f953c80fea39; GRASS GIS 8.5.0 reference; five patterns written but module execution and outputs explicitly unverified; CI static checks only. | Installation guide added and linked; runtime not verified | Install exact vendor build and matching PyGRASS/Python stack; test disposable location/mapset before analytical use. |
| [saga-cookbook](https://github.com/ZQM-Computing/saga-cookbook) | README blob 1724cbd0a108ad96f04e29217e99369f0780f640; SAGA 9.12.4 saga_cmd reference; implemented pattern only inspects CLI help; no algorithms executed. | Installation guide added and linked; runtime not verified | Capture exact target CLI help on isolated host; do not claim terrain/hydrology runtime. |
| [whitebox-cookbook](https://github.com/ZQM-Computing/whitebox-cookbook) | README blob 9c8933945ec553b5dfced2813b82e5b789f7b724; WhiteboxTools 2.4.0 reference; CI validates synthetic fixture/shell but does not execute terrain/hydrology/LiDAR algorithms. | Installation guide added and linked; runtime not verified | Verify binary/version and exact CLI options on target OS; synthetic output only; no production processing claim. |
| [cloudcompare-cookbook](https://github.com/ZQM-Computing/cloudcompare-cookbook) | README blob 2c5d0f6127fe3f5a0baa3fb10553dac107c5d2c6; CloudCompare 2.13.2 reference; CLI inspection only, Windows builds may open GUI instead of returning help; no point-cloud processing patterns executed. | Installation guide added and linked; runtime not verified | Validate exact platform CLI mode and timeout on isolated host; no point-cloud processing claim. |
| [pgpointcloud-cookbook](https://github.com/ZQM-Computing/pgpointcloud-cookbook) | README blob 78bb8471dc6e24628039739d8fd5076579895306; PostgreSQL/PostGIS/pgPointCloud 1.2.5 and PDAL prerequisite; only read-only extension-version check implemented; no installation or mutation. | Installation guide added and linked; target DB check not executed | Use PostgreSQL-major-compatible extension package and read-only DB role; never auto-install/upgrade extensions. |
| [osmnx-cookbook](https://github.com/ZQM-Computing/osmnx-cookbook) | README blob 38fec0bb713d162270b058cf41e8b1526cfbf444; OSMnx 2.1.1 historical Python 3.12 venv; pinned requirements and offline synthetic graph/route artifacts; live Overpass deliberately unset and scope pending. | Installation guide added and linked; offline CI evidence reported, no independent install | Keep OX_DEMO_PLACE unset; validate live Overpass only with approved place and rate policy. |
| [timescaledb-cookbook](https://github.com/ZQM-Computing/timescaledb-cookbook) | README blob 803f054b9741d8aebaa9506427ff6b06f7ac7a81; Offline fixture/tests stdlib; PostgreSQL 17/TimescaleDB/PostGIS optional future live stack; install guide separates no-dependency fixture from service. | Installation guide added and linked; clean install not executed | Pin service/image and extensions before live integration; disposable DB only. |
| [metpy-cookbook](https://github.com/ZQM-Computing/metpy-cookbook) | README blob b1fb22fc503b7e6df30bb48493c1472541179b47; Offline dew-point fixture stdlib; MetPy optional future live dependency; guide documents isolated optional package path. | Installation guide added and linked; clean install not executed | Add version pins only when live MetPy example is implemented; verify separately. |
| [earthengine-cookbook](https://github.com/ZQM-Computing/earthengine-cookbook) | README blob 8c83c4c9d65300a75b703f17e0a4f44493c518bc; Offline NDVI fixture stdlib; Earth Engine API/account/auth only for optional live passes; guide separates no-auth fixture from user-managed authentication. | Installation guide added and linked; clean install not executed | No credentials or authentication during install check; pin API package when live example is implemented. |
| [pymupdf-cookbook](https://github.com/ZQM-Computing/pymupdf-cookbook) | README blob 52e558ae1874a9ebf7424e9125753f88491963e7; `requirements.txt` pins the official PyMuPDF 2.0 release published 2026-10-19; Python 3.12 install path. | README now correctly identifies 2.0 as an official upstream release; guide and requirements already pin it; no clean install or example execution | Keep `pymupdf==2.0`; verify Python 3.12 wheel/install and synthetic extraction/redaction behavior in isolated environment; review AGPL/commercial licensing. |
| [pdfplumber-cookbook](https://github.com/ZQM-Computing/pdfplumber-cookbook) | README blob 1e27d78e7eeb18c282df2b936c2456e1e0971e21; requirements pin `pdfplumber==0.11.10`, official `pymupdf==2.0`, `pandas==3.1.2`; Python 3.12. | PDF dependency claims corrected against upstream metadata; pandas now pinned; no clean install or example run | Transitive dependencies remain unlocked; upstream pdfplumber 0.11.11 is newer than cookbook pin and needs compatibility validation before upgrade. |
| [gdal-cookbook](https://github.com/ZQM-Computing/gdal-cookbook) | README blob 07b6a7c1abadc4b6037f89be508bf9d00f045dae; GDAL CLI >=3.6, Bash, Python >=3.11, matching `python3-gdal` ABI and `python3-numpy`; Ubuntu 24.04+ package path. | README/guide now list NumPy and test GDAL+NumPy imports with same system Python; no install run | Validate Ubuntu package versions and actual Python bindings; do not mix apt GDAL bindings with pip wheels; no independent clean-room test. |
| [cog-cookbook](https://github.com/ZQM-Computing/cog-cookbook) | README blob 2fcb1d456d04e5bb235ccb2d185c36e671c1e3db; GDAL 3.6+ CLI and optional xarray/rioxarray now declared in requirements-xarray.txt; direct versions remain unpinned. | Added requirements file and install/import verification commands; no clean install | Pin and validate xarray/rioxarray compatibility; keep GDAL COG driver check and TiTiler service separate. |
| [geoparquet-cookbook](https://github.com/ZQM-Computing/geoparquet-cookbook) | README blob fc46769b2e7deed7741f64103bb5d101daba2cee; Python >=3.10; DuckDB ==1.5.6; optional `[cog]` and `[spark]`; Spark needs Java 17+ and `JAVA_HOME`; DuckDB Spatial/H3 extensions download at first use. | README/guide corrected COG entrypoint, exact DuckDB pin, Spark JVM prerequisites and extension egress requirement; no install test | Lockfile/resolved dependency matrix absent; no offline extension bundle; Spark and COG optional paths not executed. |
| [pdal-cookbook](https://github.com/ZQM-Computing/pdal-cookbook) | README blob dc7416c5fa94bfbf56c9b7b7ebd347d5762e15e3; PDAL 2.10.0 target, Python 3, Bash; pattern 02 requires LAZ reader/writer codec; pattern 04 requires `writers.pgpointcloud` plus disposable PostGIS/pgPointCloud DB. | Installation guide now enumerates per-pattern drivers, codec gate, source-build/package evidence, and database safety; no runtime install or execution | No pinned OS/package matrix; exact 2.10.0 driver/LAZ capabilities unresolved; pattern 04 mutates configured DB and temporarily writes credentials into temp pipeline JSON; test only isolated disposable DB. |
| [rasterio-cookbook](https://github.com/ZQM-Computing/rasterio-cookbook) | README blob aa76e80e3d599b05c20e16ef3dec4c7167fddf88; requirements-test now selects Rasterio 1.4.x on Python 3.11 and Rasterio 1.5+ on Python 3.12+; NumPy >=1.26 baseline, Rasterio 1.5+ requires NumPy >=2 and GDAL >=3.8. | Added Python-version environment markers and documented native runtime matrix; no clean install or tests run | CI currently targets Python 3.11 and therefore resolves Rasterio 1.4.x; add an isolated Python 3.12+ validation lane only after runner isolation is verified. |
| [rio-cogeo-cookbook](https://github.com/ZQM-Computing/rio-cogeo-cookbook) | README blob 9dca55e4c60e17558dd326061156f0eb6488b92c; rio-cogeo 7.0.4 supports Python >=3.11; recommended Rasterio 1.5+ path requires Python >=3.12, NumPy >=2, GDAL >=3.8. | Official release metadata and pyproject dependencies verified; guide has OS-specific venv commands, CLI and runtime checks; no install test | Existing README's Python 3.12+ recommendation is coherent for Rasterio 1.5+, but the package itself supports 3.11; no tested lockfile or COG runtime validation. |
| [exiftool-cookbook](https://github.com/ZQM-Computing/exiftool-cookbook) | README blob b80236c0dc4791b43c5f98223252fb694f6336f1; Offline stdlib metadata fixture; ExifTool native binary optional for live files; no external binary in offline path. | Installation guide added and linked; live tool not verified | Verify vendor binary/version; protect GPS/device metadata and preserve original evidence. |
| [stac-cookbook](https://github.com/ZQM-Computing/stac-cookbook) | README blob 14afc06b7fbb98787eae5367743deedc0f4a3295; PySTAC >=1.9/Rasterio >=1.3; optional stac-fastapi/Uvicorn; GDAL COG driver required for COG pipeline; no lock. | Installation guide added and linked; no clean install | Verify GDAL COG driver and pin server dependencies; do not treat pyproject metadata as lockfile. |
| [geospatial-api-reference](https://github.com/ZQM-Computing/geospatial-api-reference) | README blob e51ed27a88af380f6ab2386b81e6061fc6885061; Python 3.11+, requirements runtime/dev; FastAPI/Uvicorn sample mode and optional Docker Compose PostGIS mode; synthetic sample. | Installation guide added and linked; no clean install | Bind loopback and review Compose images/ports/volumes; sample-mode CI not PostGIS or OGC conformance. |
| [maplibre-cookbook](https://github.com/ZQM-Computing/maplibre-cookbook) | README blob 556d789a113065a36c4d057608b05e0a34d1c6b2; Standalone HTML, no build; MapLibre GL JS 4.0.0 from unpkg CDN; local Python HTTP server optional; tile sources separate external dependencies. | Installation guide added and linked; no install needed | Review CDN integrity/version and tile-source terms; vendor exact assets for offline use. |
| [geoserver-cookbook](https://github.com/ZQM-Computing/geoserver-cookbook) | README blob 19884ae699d3b2e6c212b9c16bd90dfea1a83734; Java 17/21; 2.28.6 maintenance integration target; PostgreSQL 16/PostGIS 3.5; Python 3.11+ stdlib. | Installation guide separates 2.28.6 reproducibility target from 3.0.3 production stable; official release notes identify 2.28.6 as a security maintenance release; no local services started | Treat 2.28.6 as a maintenance reproduction target only; evaluate 3.0.3 and exact matching extensions/data-directory migration before new production deployment; no live service validation. |
| [titiler-cookbook](https://github.com/ZQM-Computing/titiler-cookbook) | README blob 93cc54c6829f66461237efde2d4937cd2ce14ec7; Python >=3.11; exact `titiler-application[server]==0.25.0`; Rasterio for local COG generators; `curl`; Bash/WSL2/Git Bash for scripts; pgSTAC stack for patterns 03/06. | Replaced vague package names with upstream v0.25.0 package metadata and copyable venv/install/import checks; documented loopback service and SSRF guard | No lockfile or OS matrix; no package resolution/install/server start; pgSTAC integration and catalog-write patterns remain untested. |
| [pgstac-cookbook](https://github.com/ZQM-Computing/pgstac-cookbook) | README blob c4d87d87c85e6440e1aaf74422f74cb97fb2a637; cookbook pins pgSTAC 0.10.0 migration, psycopg 3.2.9 and psycopg-pool 3.2.6; upstream pypgstac 0.10.3 released 2026-12-15; PostgreSQL >=13, PostGIS >=3, btree_gist required. | Hardened migration script to use one PG* target for migration and verification and require explicit PGSTAC_CONFIRM_TARGET; no migration executed | Keep 0.10.0 until migration compatibility and tests are run; verify required extensions (including unaccent) and PostGIS public-schema requirement on disposable database. |
| [martin-cookbook](https://github.com/ZQM-Computing/martin-cookbook) | README blob be72e09080c1ee9c66e18fe07e6a6e4991fde957; Martin 1.16.1 container + psycopg 3.2.9; PostgreSQL/PostGIS required; smoke test configured but CI success must be checked per commit. | Installation guide added and linked; service not run in audit | Use disposable DB and loopback 13000 listener; verify exact image and test result; no production database. |
| [mapserver-cookbook](https://github.com/ZQM-Computing/mapserver-cookbook) | README blob 344eb48a4541eb0e06de3fb30ebcd2cd4bdb4537; MS4W 5.2.0 Windows fleet reference; Linux distro package path; MapServer/GDAL native binaries. | Installation guide documents separate Windows/Linux binary provenance and `mapserv -v`, `map2img -v`, `gdalinfo --version`; local render only, no WMS service validation | Record exact MapServer/GDAL/PROJ versions from target MS4W or distro; CI render is Linux packaged tool evidence, not Windows fleet validation. |
| [geonetwork-cookbook](https://github.com/ZQM-Computing/geonetwork-cookbook) | README blob 3829acf43e65d96995d64e5bcb98b484f844620c; GeoNetwork 4.4.12 Jetty bundle/Java 21; optional Elasticsearch integration; four patterns design-stage. | Installation guide present and README link verified; runtime not verified | Verify release-specific Java and Elasticsearch compatibility and API behavior. |
| [elasticsearch-cookbook](https://github.com/ZQM-Computing/elasticsearch-cookbook) | README blob 5556e5622243e388618b3d4d1c26fe25b84f767f; Elasticsearch 8.19.13 single-node target; security-disabled examples strictly disposable/loopback; CI does not launch service. | Installation guide present and README link verified; runtime not verified | Keep service loopback-only and disposable; never expose security-disabled node. |
| [geonode-cookbook](https://github.com/ZQM-Computing/geonode-cookbook) | README blob 374630829fcea86e7a23c7eeb3117e44d24af91f; GeoNode requires release-matched Compose, PostGIS/PostgreSQL and GeoServer; repository lacks standalone pinned stack. | Installation guide present and README link verified; runtime not verified | Use upstream release-specific deployment; no inferred Compose stack or production provisioning. |
| [osrm-cookbook](https://github.com/ZQM-Computing/osrm-cookbook) | README blob cb5889a8ac24c346820394c0cdbc3e85eaed1ea9; Offline route fixture stdlib; live OSRM needs backend release, OSM extract and preprocessing; none pinned in repo. | Installation guide present and README link verified; runtime not verified | Keep offline fixture distinct; pin isolated local routing deployment and licensed extract. |
| [pelias-cookbook](https://github.com/ZQM-Computing/pelias-cookbook) | README blob 58cd061ed60e5aaf83f9e5a649afdca65348e900; Offline geocoder fixture stdlib; live Pelias requires Compose, Elasticsearch, importer services and authorized regional data; no pinned deployment. | Installation guide present and README link verified; runtime not verified | Pin full Pelias stack and source-data license/region; use disposable resources. |
| [pystac-cookbook](https://github.com/ZQM-Computing/pystac-cookbook) | README blob 4f4683cb4f2fda06fe44c23a5226a886386a55f9; PySTAC package setup documented in existing guide; patterns remain design-only and no dependency lock. | Installation guide present and README link verified; runtime not verified | Pin exact PySTAC dependencies and validate patterns in isolated env. |
| [mapproxy-cookbook](https://github.com/ZQM-Computing/mapproxy-cookbook) | README blob 5a01fa70c1829341822bfdfaedc07d3607671145; MapProxy 7.0.0 historical target; four patterns design-only; isolated package install/version check documented. | Installation guide present and README link verified; runtime not verified | Verify exact release and sample config/service behavior on disposable local endpoint. |
| [qgis-resources](https://github.com/ZQM-Computing/qgis-resources) | README blob e38e13999595091b2602d9fec495311f28b90a1d; QGIS/PyQGIS matching runtime; manual plugin profile install; historical OS/runtime evidence differs; CI runner isolation also relevant. | Installation guide present and README link verified; runtime not verified | Use QGIS-matched Python bindings and isolated profile; do not dispatch persistent self-hosted runner until isolation is verified. |
| [qgis-cookbook](https://github.com/ZQM-Computing/qgis-cookbook) | README blob 115f9dc61f17e3dde1e8c7df20c63b44313bc5bd; QGIS 3.44 LTR desktop install; PyQGIS must match bundled QGIS/Python/GDAL/GEOS/PROJ. | Installation guide now gives Windows OSGeo4W/standalone, macOS signed DMG, Linux distro-specific route, PyQGIS/Processing checks; examples still design-only | Current upstream LTR is 3.44.16; historical fleet note 3.44.15 retained as historical; no runtime validation; no PyPI `qgis` substitution. |
| [webodm-cookbook](https://github.com/ZQM-Computing/webodm-cookbook) | README blob a194950514424099f154e398bf490b8405df4360; Offline task-status fixture requires Python 3.11+ only; live photogrammetry requires WebODM/Docker Compose, substantial compute/storage and authorized imagery; no pinned stack. | Existing guide linked; offline path documented, live stack absent and unvalidated | Keep live deployment out of host fleet; pin one WebODM release, Docker/Compose, image digests, resources and cleanup before controlled test. |
| [proxmox-ceph-operations](https://github.com/ZQM-Computing/proxmox-ceph-operations) | README blob 4746717e4258021b8d0ee822b2a92755c6b5c1b2; Operational runbooks, not an installer/cookbook; scripts require pre-existing Bash, Proxmox VE and Ceph vendor CLIs; scripts are read-only, runbooks may mutate cluster/storage. | Existing guide linked; no software install or cluster changes appropriate | Retain manual vendor-managed status; validate only read-only scripts on authorized nodes; all mutating runbooks require separate approval and recovery plan. |
| [ollama-fleet-cookbook](https://github.com/ZQM-Computing/ollama-fleet-cookbook) | README blob e7470485f1db4fc0f8f410bc2560947ed18b25a0; Python 3.11+, NumPy, Bash/curl/jq; Ollama is vendor-installed on inference hosts; offline RAG self-test needs no server; model sync can download multi-GB models and mutates remote hosts. | Existing guide linked; offline Python path documented, clean install not executed | Pin NumPy and Python support; keep model pulls/sync excluded from setup and require license/capacity/operator review. |
| [minio-cookbook](https://github.com/ZQM-Computing/minio-cookbook) | README blob e97d45312f846d13a59543fd5e81a6049767ec78; pinned MinIO source tag go.mod requires Go 1.24.8; script also needs Git, curl, Bash/Unix utilities and throwaway MINIO_ROOT_USER/PASSWORD. | Installation guide and pattern docs now state exact Go toolchain, loopback-only behavior, env requirements, cleanup and Bash-on-Windows boundary; no build run | Use WSL2/Git Bash on Windows; validate exact tag/build/readiness and credentials handling in isolated disposable environment; no S3 round-trip yet. |
| [nodered-cookbook](https://github.com/ZQM-Computing/nodered-cookbook) | README blob 9b05983ad1e62b1537fea0466bef5cd3e93d02d7; Offline flow fixture uses Python stdlib only; optional Node-RED 5.0.9 requires compatible Node.js/npm; PostgreSQL and MQTT separate optional services; no live instance or node tested. | Existing guide linked; offline pattern is documented, live integration unvalidated | Record Node.js version range supported by Node-RED 5.0.9 and project-local userDir/node dependencies; no global install assumptions. |
| [grafana-cookbook](https://github.com/ZQM-Computing/grafana-cookbook) | README blob 01b17935a45fa3c17d3df8cc5dbeceb48f54b31e; Grafana 13.2.4 historical target; patterns design-only. Pattern 01 stores session cookie/API responses in fixed /tmp, lacks robust HTTPS/error handling and cleanup; unsafe with real credentials. | Existing guide linked; vendor setup path documented; pattern 01 explicitly blocked | Harden script before execution: private mktemp dir, restrictive permissions, trap cleanup, HTTPS verification, HTTP status checks, no secret logging; do not test on fleet. |
| [prometheus-cookbook](https://github.com/ZQM-Computing/prometheus-cookbook) | README blob d52b3ca306f616c6e5f146a66b8f9c3ea15b6de5; Prometheus 3.15.1 and windows_exporter 0.32.0 historical targets; guide requires vendor release/checksum validation, promtool and disposable metrics; no runtime CI. | Existing guide linked; vendor install and validation steps documented, runtime unverified | Verify exact release availability/OS architecture and checksums; keep exporter loopback/trusted network; no fleet target. |
| [mosquitto-cookbook](https://github.com/ZQM-Computing/mosquitto-cookbook) | README blob 23f5a1afe70fc4a1b59d44ae9d30b024918d3bb1; Mosquitto 2.1.2 historical; broker/client binaries from matching trusted source; anonymous listener test-only; patterns have no runtime validation. | Existing guide linked; vendor installation path documented, broker behavior unverified | Confirm 2.1.2 target availability and test pub/sub/QoS/auth on loopback with throwaway credentials; never expose anonymous listener. |
| [portainer-cookbook](https://github.com/ZQM-Computing/portainer-cookbook) | README blob 6b7fc9db9ff15347431c5f5b7eb2d212bd1ee07d; Offline container-record fixture uses Python stdlib; live Portainer needs existing Docker Engine and vendor-managed Portainer CE; Docker socket grants host-admin-equivalent access. | Existing guide linked; offline pattern documented, service unvalidated | Use disposable Docker host, least-privilege access, private UI/TLS and throwaway credentials; never mount production Docker socket for cookbook tests. |
| [caddy-cookbook](https://github.com/ZQM-Computing/caddy-cookbook) | README blob 3daba2e6bb0a7403e49467fd2182a4d8671834fc; Offline Caddyfile fixture uses Python stdlib; live reverse proxy requires Caddy and backend; public ACME requires controlled domain/DNS/reachable challenge ports. | Existing guide linked; offline pattern documented, proxy/TLS unvalidated | Validate only private disposable config; no public DNS/firewall/certificate issuance or production proxy changes. |
| [authelia-cookbook](https://github.com/ZQM-Computing/authelia-cookbook) | README blob 88bf9be8fe76a1e10d93b5a2254132e24cfde38f; Docker Engine/Compose + Python 3.11+ stdlib smoke tests; README reports pinned local Compose runtime tests including auth denial, synthetic session, identity headers/spoofing and loopback-only ports. | Existing guide linked; repository reports runtime-tested pinned fixture, not production certification; no execution in this audit | Keep throwaway password, loopback-only ports and isolated Compose project; verify image digests, TLS behavior and exact teardown before local execution. |
| [uptime-kuma-cookbook](https://github.com/ZQM-Computing/uptime-kuma-cookbook) | README blob b45d827e7f107340bc2e86399da0b2b8f7233a83; Offline monitor-heartbeat fixture uses Python stdlib; live Uptime Kuma requires Docker/vendor release but repo has no pinned image or Compose quickstart. | Existing guide linked; offline path documented, live service not implemented | Pin supported release/image, persistence volume, port, admin/notification setup, backup/upgrade and cleanup before service test. |
| [datahub-cookbook](https://github.com/ZQM-Computing/datahub-cookbook) | README blob 83447da8670633b42cce1fbfc736b7e2f7045f27; Offline dataset-URN fixture uses Python stdlib; live DataHub requires full release-specific deployment profile and backing services; no pinned manifest. | Existing guide linked; offline path documented, live stack not implemented | Document exact DataHub image set, backing services, Compose/Kubernetes versions, storage, health checks and teardown before integration. |
| [vaultwarden-cookbook](https://github.com/ZQM-Computing/vaultwarden-cookbook) | README blob ca4ab0fe7610b87a22f4341bc53386b9b0a35486; Synthetic SQLite/file recovery drill uses Python stdlib; generated DB is not Vaultwarden app schema; live service/image unpinned and live restore unverified. | Existing guide linked; synthetic artifact drill described, not application-consistent recovery | Preserve no-overwrite guard; never use real vault data/keys; validate application-aware backup/restore only with isolated synthetic account. |
| [prefect-cookbook](https://github.com/ZQM-Computing/prefect-cookbook) | README blob c5858f0e96fc9676194a4f8d13399d3a2006c728; Python 3.11.17/Prefect 3.9.0/dlt 1.31.0/DuckDB 2.0.0 local synthetic flow reported in CI; server/worker/Postgres unvalidated. Workflow runs self-hosted zqm-linux on pull_request. | Installation guide updated to qualify runner trust boundary; historical pass is not clean-machine proof; do not dispatch until runner isolation/PR safety verified | Keep self-hosted workflow gated; reproduce locally or on ephemeral isolated runner; preserve local 20-row/20-ID assertions and cleanup. |
| [nifi-cookbook](https://github.com/ZQM-Computing/nifi-cookbook) | README blob 679224e7035e935ae3540a82857f6a9a01fc04f9; Apache NiFi 2.12.0/Java 21 target; optional PostGIS/JDBC; no CI/runtime flow validation; processor properties and service security remain unverified. | Existing guide linked; vendor install guidance only, no live service test | Pin Java/NiFi/JDBC versions, configure HTTPS/auth/encryption/private bind, verify processors and PostGIS against disposable services. |
| [dlt-cookbook](https://github.com/ZQM-Computing/dlt-cookbook) | README blob 08a6368355385f82e1493e44678a8423190909b3; dlt 1.31.0/Python 3.11+ pinned package; DuckDB version/transitive lock not pinned; Postgres and Prefect are separate optional services; examples design-only. | Existing guide linked; install commands provided, pipeline/runtime not verified | Add lock including DuckDB and adapter extras; verify synthetic ten-row replace semantics before Postgres/Prefect integration. |
| [dbt-cookbook](https://github.com/ZQM-Computing/dbt-cookbook) | README blob 84d6720d1d77c1f4c808213304aa030800756094; `requirements-postgres.txt` now pins dbt Core 1.12.6 and dbt-postgres 1.11.0; dbt-duckdb adapter remains unresolved. | Installation guide uses the pinned manifest on POSIX and PowerShell; examples remain design-only and no install/test run | Resolve/pin dbt-duckdb adapter and compatibility; test dbt debug/compile on disposable database; do not alter pg_hba or shared DB. |
| [airflow-cookbook](https://github.com/ZQM-Computing/airflow-cookbook) | README blob 34731f6025250a84809a7f9f5f01dfc9fdde04ae; Apache Airflow 2.10.5/Python 3.11; official matching constraints install commands now explicit; optional Docker Compose deployment; no runtime validation. | Guide updated with exact POSIX/PowerShell constraints install commands; deployment remains unverified | Record constraints content hash and resolved packages; test DAG import/task in disposable Airflow; validate container Python separately. |
| [redpanda-cookbook](https://github.com/ZQM-Computing/redpanda-cookbook) | README blob fe00ae72b7dc922df16d93049ba956951edb11f8; Redpanda broker via Docker and rpk client; no pinned image or verified Compose deployment; docs point to vendor install and disposable topics. | Existing guide linked; vendor install path documented, broker and pipelines unverified | Pin image/digest and listener config; test topic produce/consume/schema/retention and delete only disposable topics. |
| [airbyte-cookbook](https://github.com/ZQM-Computing/airbyte-cookbook) | README blob 7bde424f061b27fba70de9bb61cbf07805bd6414; Offline source-definition fixture uses Python stdlib; live Airbyte requires release-matched abctl plus Docker/kind/Kubernetes and supporting services; no pinned deployment or connector test. | Existing guide linked; live stack unimplemented/unverified | Pin Airbyte/abctl/kind/Docker versions and deployment profile; test only authorized source and disposable destinations. |
| [meltano-cookbook](https://github.com/ZQM-Computing/meltano-cookbook) | README blob a9cb35da5b8e064031602ec6eebfd44bf7ace2b7; Offline Singer extractor/loader fixture uses Python stdlib; live Meltano version, plugins, lock state, Python and destinations are unspecified. | Existing guide linked; no live environment reproducible yet | Select/pin Meltano release and Singer tap/target/plugin dependencies; record lock and disposable destination validation. |
| [superset-cookbook](https://github.com/ZQM-Computing/superset-cookbook) | README blob 111d99a561e242dbe4ce8012269b9717d76ac6d0; Offline chart fixture uses stdlib; live Apache Superset requires release-matched deployment, metadata DB/cache, SECRET_KEY/admin bootstrap; no pinned Compose stack. | Existing guide linked; live service and datasource integration unverified | Pin Superset image/config and metadata DB/cache versions; generate throwaway secrets and bind UI privately. |
| [streamlit-cookbook](https://github.com/ZQM-Computing/streamlit-cookbook) | README blob c06781b5814537d0ce5e6c0f79a17797c2f0668d; requirements.txt now declares `streamlit==1.66.1` and direct `pandas` dependency; app entrypoints are 01–03. | Installation guide now uses requirements file and exact loopback app paths; pandas remains unpinned; no app runtime validation | Add pandas lock/constraints; verify each app and external map CDN separately; keep Streamlit bound to loopback. |
| [folium-cookbook](https://github.com/ZQM-Computing/folium-cookbook) | README blob 91fb4c0c6012b4433d019561dfcf802debce0836; Folium 0.20.0 pinned; Python 3.11/3.12 synthetic map tests reported; browser/CDN behavior not covered; CI runs self-hosted zqm-linux on pull_request. | Guide updated with self-hosted runner/pull_request safety warning; no audit execution | Do not dispatch or accept untrusted PRs on persistent runner until isolation verified; validate browser/CDN separately. |
| [keplergl-cookbook](https://github.com/ZQM-Computing/keplergl-cookbook) | README blob 8c24d0f778efb0f0f3eca0346e376731e206394d; requirements.txt pins `setuptools==80.9.0` and `keplergl==0.3.7`. | Installation guide now installs from requirements.txt; notebook/browser path remains design-only | Add transitive lock and verify notebook rendering/browser compatibility in disposable environment. |
| [plotly-cookbook](https://github.com/ZQM-Computing/plotly-cookbook) | README blob 93f2d2c0b501eee1f5d37a8c6b335a62348373e3; requirements.txt pins `plotly==7.1.0`. | Installation guide now installs from requirements.txt; import only, no example/browser validation | Add lockfile and test synthetic HTML/browser behavior and optional export dependencies. |
| [scrapy-cookbook](https://github.com/ZQM-Computing/scrapy-cookbook) | README blob 0d784e344d650be643b094353f82bedc2bd2ad26; Scrapy 2.19.0/Python 3.11+; pinned per-example requirements; optional PostgreSQL 15 service tests/backup restore; CI workflow runs self-hosted zqm-linux on pull_request, uses sudo apt repo/key setup and destructive test env. | Guide updated with critical self-hosted runner/PR warning; no crawl, CI or DB test executed | Do not dispatch workflow until runner isolation/public-PR boundary verified; preserve crawl scope, robots, bounded pages and disposable DB. |
| [theharvester-cookbook](https://github.com/ZQM-Computing/theharvester-cookbook) | README blob c183264739ed86c10175ea18623e302ecfdcf56c; Offline synthetic normalization uses stdlib; live theHarvester 4.11.1 must be installed from upstream source/tag, not unrelated PyPI 0.0.1 stub; passive-only authorized research. | Existing guide linked; no tool install or source query executed | Verify source tag/dependencies; passive public-source queries only on authorized scope, with provider terms/rate limits and secret handling. |
| [spiderfoot-cookbook](https://github.com/ZQM-Computing/spiderfoot-cookbook) | README blob aa3a4a0383dbb9f749db21ead86b1dd9ea6caf96; Offline event normalization uses stdlib; optional SpiderFoot 4.0.0 service unpinned; passive-only future scans, no runtime/service test. | Existing guide linked; offline path documented, live tool uninstalled | Pin release and private service configuration; restrict modules/targets to authorized passive scope; protect API keys and UI. |
| [amass-cookbook](https://github.com/ZQM-Computing/amass-cookbook) | README blob bc6fa45005cc57c042cb8f2b5d23afd420e686aa; Offline JSONL fixture uses Python stdlib; Amass v5.1.1 optional binary from official release/tarball; passive enumeration only; no binary install or query validated. | Existing guide linked; passive live use remains unverified | Verify exact OS/arch asset checksum/signature and binary version; preserve owned/authorized passive scope; no active techniques. |
| [sherlock-cookbook](https://github.com/ZQM-Computing/sherlock-cookbook) | README blob bb4bb00ec45965a17b4cb62eb22ec18b8289aa9f; Offline username-hit normalization uses stdlib; Sherlock 0.16.2 optional upstream tool; live platform checks may expose personal data and trigger rate limits. | Existing guide linked; upstream installation and live checks unverified | Pin release/dependencies in isolated venv; never query usernames without ownership/authorization and platform terms review. |
| [maigret-cookbook](https://github.com/ZQM-Computing/maigret-cookbook) | README blob 8ed152ccc5f92364b2acf0b3da1e7fd1ea8022db; Offline site-hit fixture uses stdlib; Maigret 0.6.6 optional upstream tool; live presence results can be false positives and are not identity proof. | Existing guide linked; upstream installation and live checks unverified | Pin exact release and dependencies; scope to authorized username; preserve uncertainty and avoid treating presence as identity confirmation. |
| [shodan-cookbook](https://github.com/ZQM-Computing/shodan-cookbook) | README blob 43d5a64563d966040f64394ff8ea3174faf4cf00; optional requirements-live.txt pins `setuptools==80.9.0` and `shodan==1.31.0`; offline fixture needs neither. | Installation guide now uses optional requirements-live.txt; no API key or live query used | Keep API key user-managed; install optional CLI only for authorized scope and provider terms. |
| [sentinelsat-cookbook](https://github.com/ZQM-Computing/sentinelsat-cookbook) | README blob c35821e01f8b05197cc90f1ba334c15335afec68; Offline Sentinel metadata fixture uses stdlib; sentinelsat 1.2.1 optional Python 3.11 package; Copernicus account/API and downloads are not validated. | Existing guide linked; package install documented, account/API blocked from test | Keep account credentials user-managed; no downloads without user authorization; record product IDs, terms and license. |
| [reconng-cookbook](https://github.com/ZQM-Computing/reconng-cookbook) | README blob 63f57758c2798e1a8e260c3707a8f70ac05f9f64; Offline module-result fixture uses stdlib; Recon-ng version/dependencies unpinned; resource scripts can hang without terminating exit; live modules may query external services. | Existing guide linked; upstream tool and module execution unverified | Resolve exact upstream commit and lock; review resource scripts; do not execute modules or external lookups during installation. |
| [nuclei-cookbook](https://github.com/ZQM-Computing/nuclei-cookbook) | README blob cfd6d075df398415e34214a5018eea60371fd2ce; Offline finding fixture uses stdlib; optional Nuclei binary/version not pinned; templates are executable code; scanner behavior not validated. | Existing guide linked; version/checksum guidance only, no scanner execution | Pin binary and template set; verify provenance; no template update or scan during install; active scans require exact scope authorization. |
| [misp-cookbook](https://github.com/ZQM-Computing/misp-cookbook) | README blob 8c5f0ba9d085dff0bc6966f5bbfa81a1230e1f11; Offline MISP event fixture uses stdlib; live private Docker deployment has five required secret env vars and an Authorization-header proxy patch; release/image/patch compatibility unresolved. | Existing guide linked; no Compose execution or API verification | Do not run incomplete Compose config; resolve five env names, pin images, audit patch against exact release, keep localhost/private, use synthetic indicators. |
| [intelowl-cookbook](https://github.com/ZQM-Computing/intelowl-cookbook) | README blob 03d453de9fa61fd183ae03c9aa63647490fcc943; Offline job-result fixture uses stdlib; live IntelOwl requires Docker/Compose, backing services, analyzer integrations and API keys; no pinned deployment. | Existing guide linked; live service/analyzers unimplemented and unverified | Pin exact release/image digests and all services; protect analyzer keys; synthetic observables only and private UI/API. |
| [snscrape-cookbook](https://github.com/ZQM-Computing/snscrape-cookbook) | README blob 7a69fa1ead9bba10d58cdc40c4f8fdfe0a6d7f30; Offline social-post fixture uses stdlib; snscrape version/dependencies/platform adapter compatibility unpinned; live platform access/terms may change. | Existing guide linked; upstream install and live collection unverified | Verify project maintenance and exact release/adapter support before pinning; no access-control bypass; authorized data only and privacy/retention review. |
| [ghunt-cookbook](https://github.com/ZQM-Computing/ghunt-cookbook) | README blob c001e9b9d1bb023aede708e15487e493ccbb8684; Offline Google profile fixture uses stdlib; live GHunt version/deps unpinned and requires owner-provided Google session material; session workflow not validated. | Existing guide linked; no session or account access used | Keep session material entirely user-managed; no session import/export or live account inspection during install verification; pin upstream revision. |
| [certstream-cookbook](https://github.com/ZQM-Computing/certstream-cookbook) | README blob 8c0d67abf412de50234b01ef074347c9e09c1190; Offline CT event fixture uses stdlib; live CertStream package identity/version unresolved; WebSocket feed requires outbound access and bounded stream processing. | Existing guide linked; no client install or feed connection performed | Choose exact upstream client/API; pin dependencies; implement backpressure/reconnect/dedup/retention before live continuous feed. |
| [dnsrecon-cookbook](https://github.com/ZQM-Computing/dnsrecon-cookbook) | README blob 6fe85de0f1a55ed8d9ef802ff69ec55bffa297a3; Offline DNSRecon result fixture uses stdlib; live DNSRecon version/deps unpinned; DNS enumeration and zone-transfer/brute-force checks have external impact. | Existing guide linked; no DNS queries or live tool installed | Pin release/dependencies; scope to owned/authorized domains; separately authorize query mode/rate; no zone transfer or brute-force by default. |
| [ipwhois-cookbook](https://github.com/ZQM-Computing/ipwhois-cookbook) | README blob a1f5476e0245f01d32fa187dc63094296f1047b6; Offline WHOIS/RDAP fixture uses stdlib; optional ipwhois version unpinned; live registry lookups subject to external rate/terms. | Existing guide linked; no live registry request performed | Pin release and Python deps; preserve provider provenance/lookup timestamp and avoid treating ownership/geolocation as identity proof. |
| [h8mail-cookbook](https://github.com/ZQM-Computing/h8mail-cookbook) | README blob 8072ac58571319b972edd4ea4290a536e748d7d5; Offline synthetic breach-hit fixture uses stdlib; h8mail version/provider integrations unpinned; live breach search may expose sensitive personal data. | Existing guide linked; no email/provider query performed | Pin tool/deps; use only user-owned/explicitly authorized email; never retain real breach records or keys in fixtures/logs/repo. |
| [subfinder-cookbook](https://github.com/ZQM-Computing/subfinder-cookbook) | README blob 0c15707cb775875249513080e2e3969340e6e236; Offline discovery-line fixture uses stdlib; optional Subfinder release unpinned; provider API keys optional for passive source integrations. | Existing guide linked; no binary install or enumeration | Pin binary/checksum and templates/source config; scope to owned domains; no enumeration during install checks. |
| [sublist3r-cookbook](https://github.com/ZQM-Computing/sublist3r-cookbook) | README blob cc6ef7438a9b7e1e90cd967651642748fcd2a8a0; Offline result fixture uses stdlib; legacy Sublist3r release/Python dependencies/search-engine adapters may be stale and are not pinned. | Existing guide linked; legacy runtime unverified | Confirm maintenance/Python compatibility; isolate exact commit/deps; no search-engine/DNS queries during install verification. |
| [holehe-cookbook](https://github.com/ZQM-Computing/holehe-cookbook) | README blob ece9580f91cf98091a7d7f40ab15ebafd71ce217; Offline service-check fixture uses stdlib; Holehe release/deps unpinned; live email-registration checks reveal personal account associations. | Existing guide linked; no live checks performed | Pin release and dependencies; limit to owned/authorized addresses; no bulk enumeration or account targeting. |
| [phoneinfoga-cookbook](https://github.com/ZQM-Computing/phoneinfoga-cookbook) | README blob 006b723723038b45475f8dc10b936ece5817bb92; Offline phone-result fixture uses stdlib; PhoneInfoga release/OS asset unpinned; live lookups can reveal sensitive personal data. | Existing guide linked; no binary or live lookup | Pin OS/architecture release asset and checksum; authorized numbers only; no contact, account access or tracking. |
| [blackbird-cookbook](https://github.com/ZQM-Computing/blackbird-cookbook) | README blob df7cbb2e403a27348a476f22150436cc9e4635bd; Offline account-result fixture uses stdlib; Blackbird release/dependencies unpinned; live username checks expose personal associations and can trigger provider defenses. | Existing guide linked; no tool install or live lookup | Pin exact source/deps; authorized usernames only; respect terms/rate limits; no access-control bypass or high-volume enumeration. |
| [waybackpy-cookbook](https://github.com/ZQM-Computing/waybackpy-cookbook) | README blob 7ed72e066601010404b6a0e0397accdfe1d01c6c; Offline Wayback timestamp fixture uses stdlib; optional waybackpy version unpinned; live availability/save requests contact Internet Archive and do not guarantee capture/authenticity. | Existing guide linked; package/API behavior unverified | Pin package and Python compatibility; use only authorized URLs; respect API/rate policy and distinguish archived content from authenticity. |
| [instaloader-cookbook](https://github.com/ZQM-Computing/instaloader-cookbook) | README blob 273b5d9df19e35a8e63234c110857b58a6ae8d9f; Offline synthetic post fixture uses stdlib; Instaloader release/dependencies unpinned; authenticated collection is session-gated and no session data belongs in workflow. | Existing guide linked; no package install or live platform request | Pin upstream release and deps; no session cookie collection/storage; public data only where permitted, terms/privacy/rate limits. |
| [censys-cookbook](https://github.com/ZQM-Computing/censys-cookbook) | README blob 001579dce1a22f358cd1a831e8b1e9d4bcdec573; Offline host-record fixture uses stdlib; Censys CLI package/version and CLI-vs-SDK interface unresolved; live queries require user-owned API key. | Existing guide linked; no API key or live query used | Confirm exact CLI distribution/version; store API key in secret manager; authorized scope and provider terms only. |

## Initial sample review (first ten manifest entries)

The following default-branch README blobs were fetched on 2026-12-29. This was a structural scan only; it did not execute installation or establish dependency completeness.

| Repository | README blob SHA | Observed headings |
|---|---|---|
| postgis-cookbook | 7d54bf2d9477b02f3297a70be4b837d85e81e40b | Prerequisites; Installation; Quickstart |
| duckdb-spatial-cookbook | fcbf1f4860b88ffb367bfade6130e427a675447a | Prerequisites; Quickstart |
| geopandas-cookbook | a9d89d5cdcaff8aed2fd01cacfcb06e6aa9a2e17 | Prerequisites; Quickstart |
| pgrouting-cookbook | c20f72d213a64f428b2fc6d2dc6b3c1976bded12 | Prerequisites; Quickstart |
| h3-cookbook | be5333aaa779532db8cea31184d47e8a91670b4b | Prerequisites; Quickstart |
| grass-cookbook | baa02c87ccb4d148121c8edc4ed18e05af905028 | Prerequisites; Quickstart |
| saga-cookbook | ee744412741167c22e12f57bac5a9726a22ae976 | Prerequisites; Quickstart |
| whitebox-cookbook | c888f325f8b99e686e9c1e87fdb19699b1657b39 | Prerequisites; Quickstart |
| cloudcompare-cookbook | 3f51816c808fef644a336d2525529e091e0dcc83 | Prerequisites; Quickstart |
| pgpointcloud-cookbook | 164b5fa6eaa0a6be6ff6f0c4146d8671f5fab8ec | Prerequisites; Quickstart |

## Execution order

1. Audit core local geospatial stack first: GDAL, PROJ, GEOS, QGIS/PyQGIS, GeoPandas, Rasterio, PDAL, DuckDB Spatial, PostGIS/pgRouting, H3, GeoParquet and COG tooling.
2. Audit database, service and infrastructure cookbooks: PostgreSQL extensions, STAC services, GeoServer/MapServer, TiTiler, Martin, Docker/Compose, Proxmox/Ceph, MinIO, Ollama and observability tools.
3. Audit pipelines, visualization, desktop/field, and intelligence/OSINT repositories. OSINT/security tools must have authorization and target-scope safeguards in addition to installation steps.
4. Add or correct each repository's README Installation section and docs/installation.md, dependency manifests/lockfiles, safe bootstrap/verify scripts, and exact tested environment.
5. Validate on disposable/hosted isolated environments. Do not run untrusted cookbook install scripts on persistent zqm-linux or operator production hosts.
6. Update this register only from fetched source and actual test evidence. Mark unknowns Not verified; never infer successful installation from static checks.

## Detailed findings — tranche 2 (manifest entries 11–20)

**Evidence date:** 2026-12-29. Default-branch README files and selected manifests/example READMEs were fetched directly. This is a source-level review only; no installation or workflow was executed.

| Repository | README blob SHA | Additional evidence | Finding |
|---|---|---|---|
| osmnx-cookbook | b06c806e3aa237e543cffb0698ea99fe0443d935 | requirements.txt 7053123d0a051eba76fd961f32fa3e5fa2f13e4e | Has bounded requirements and offline workflow; README's fleet-specific Windows venv is not portable. |
| timescaledb-cookbook | 06b20991c75de0f52eaaf5f3a89752d699c3e564 | examples/pattern.py b053cc4841810b9d890d98ae27e905e4eb6c30bc | Offline path uses stdlib; PostgreSQL 17/TimescaleDB/PostGIS are future live requirements, not current offline prerequisites. |
| metpy-cookbook | 9f0a4c5990314f3fdda29f22923b67e5f30eaa4f | examples/pattern.py e915b0a8c803bbc93123308059f384bb921a4ec6 | Offline formula uses stdlib; MetPy is listed for future live patterns, not required by current fixture. |
| earthengine-cookbook | 788334448ef6b6f673cc13f0f5da35ad97f69490 | examples/pattern.py 4d609b1d65638b811befc27666b8a69c2310bc2f | Offline NDVI fixture uses stdlib; Earth Engine API/account are future live-pass prerequisites. |
| pymupdf-cookbook | 670edeee696cb6f6d89dc21af54c4c121ac796d5 | example README 7e43add1d463a80f4570be14dcba35a2d36fe284 | All patterns design-only; install instructions depend on historical Node-1 wave11 venv, PyMuPDF 2.0. |
| pdfplumber-cookbook | 3c6ba3f38afef44fced7beeab93798fd71ed36b5 | example README 9affbbdc1f8b0b854104ebf28bda08d720a6fb2f | All patterns design-only; direct dependencies include pdfplumber 0.11.10 and PyMuPDF 2.0; pandas is described as inherited from Streamlit. |
| gdal-cookbook | 56c96306cc94110cec51b241df49df7827b5cff6 | pyproject.toml 2970e7bb32de2e0ec1b45653df61f232ba5b2319 | Ubuntu apt instructions exist; Python integration's NumPy/GDAL ABI requirements and dev dependency manifest need clarification. |
| cog-cookbook | c6b407fdb0801cd951b3a2f45ca75644da01d9f5 | pyproject.toml 497f39cf6db276c140ad97b82e2ed5cf2b432b3e | Ubuntu GDAL + global pip instructions; pyproject lacks xarray/rioxarray runtime dependencies despite examples requiring them. |
| geoparquet-cookbook | 77662d577c84d09479c2db9998ae175e44145637 | pyproject.toml 53c665ca7f0bb91cfc371a6d3578673ec6be9d6f | Has venv and extras; most dependencies unbounded and no lockfile observed in this inspection. |
| pdal-cookbook | ad84b8b69d36b262c04eb0d76558939fad9f21fe | example README 5ce09519cf196bca564b6573884bb4b72fe51526 | PDAL 2.10.0 and Bash listed; no runtime-validated install path, PDAL flags/LAZ/database paths remain unverified. |


## Installation documentation implemented

Three repositories now have repository-local `docs/installation.md` guides linked from their README files:

- `timescaledb-cookbook`: current standard-library offline pattern separated from optional PostgreSQL 17/TimescaleDB/PostGIS live requirements; no database mutation in offline path.
- `metpy-cookbook`: standard-library offline dew-point example separated from optional MetPy installation for future live patterns.
- `earthengine-cookbook`: standard-library offline NDVI fixture separated from optional Earth Engine Python API and user-managed authentication.

These documentation changes were committed to each repository's default branch and read back. No install commands were executed; clean-environment reproducibility remains unverified. Commits: `ee04d43fb48b2fc06fa0ee7eeec6f42fd4a37549`, `165241255f4e5409183c469b40a68376c5e63ee9`, `17c1b88eb3517cbec8985b974daf04f671b5654f`.


## Detailed findings — tranche 3 (manifest entries 21–30)

**Evidence date:** 2026-12-29. Current default-branch README files were fetched directly. No installer, workflow, container, database, or hosted service was executed.

| Repository | README blob SHA | Installation finding |
|---|---|---|
| rasterio-cookbook | d8d4f954f625a5f38c12511d0004ed8a74374680 | Python 3.11+, Rasterio/GDAL and NumPy; requirements-test.txt; synthetic examples 01–03 runtime-tested according to README; example 04 remains design-only. |
| rio-cogeo-cookbook | 5b9e3c22363523e73ffe7994b1cfa4bfc2cbaa6c | Python 3.11+, rio-cogeo; four patterns design-only; no portable install command. |
| exiftool-cookbook | 4bc5c13d69e5a14740d7bcd1412a98bc1d988bc2 | Offline stdlib fixture; ExifTool only for future live passes; no offline install instructions. |
| stac-cookbook | 73df0461942e2c73d7013ae1e8c14f4ff3321b8f | pystac/rasterio install; GDAL COG driver required for COG path; install command uses global pip; dev requirements separate. |
| geospatial-api-reference | e9ab74ccc711fab764438db3cc61dadd4d0569e1 | requirements.txt and optional Docker Compose PostGIS stack; sample mode zero-infrastructure; loopback disposable database. |
| maplibre-cookbook | e864b4b18c2435f5d4a29eb7e84411782807a52e | Browser-only static examples load MapLibre GL JS 4.0.0 from unpkg; no package install/build; network required. |
| geoserver-cookbook | 0aea124f6b33a25d67454e3dd9c3710e91aae26e | GeoServer 2.28.6, PostGIS/PostgreSQL, Python 3.11+, Bash; pattern 01 only, external disposable service and credentials required. |
| titiler-cookbook | d8e93cce14546dbe1a0772d85262e3dad02d46a1 | TiTiler 0.25.0, Python 3.11+; six patterns design-only; no runtime-validated quickstart. |
| pgstac-cookbook | 72bc86ee21afa5abf3bdbafeb85cae28086dcde8 | pgSTAC 0.10.0 and psycopg client dependencies pinned; disposable PostgreSQL/PostGIS migration requires elevated DB privileges. |
| martin-cookbook | 05a3828359d7d30397f072cc02cab5ef8322d1b8 | Martin 1.16.1 container and psycopg 3.2.9; disposable PostGIS DB smoke path, loopback test listener and separate DB cleanup. |


## Detailed findings — tranche 4 (manifest entries 31–40)

**Evidence date:** 2026-12-29. Default-branch README files and selected plugin/setup documentation were inspected. Installation guides were added to all ten repositories and linked from their READMEs. No software was installed, no services were started, and no workflows were dispatched.

| Repository | README blob SHA | Installation evidence / boundary |
|---|---|---|
| mapserver-cookbook | 1f57a9c6787252dd50d04779558883fd4a3d48ef | MS4W 5.2.0 target; map2img and GDAL local render. Linux packaged render does not validate Windows MS4W or HTTP WMS. |
| geonetwork-cookbook | 07a2a057cba8a9921d7bdd42a3842da0c40a87bf | GeoNetwork 4.4.12, Java 21, optional Elasticsearch. All patterns design-stage; compatibility and API gates unresolved. |
| elasticsearch-cookbook | 98855914204dd5f4b0e27cd1b8e5e60c09819819 | Elasticsearch 8.19.13 single-node; security-disabled sample must remain isolated and loopback-only. No runtime quickstart. |
| geonode-cookbook | 9f33f589ae4abf2d0ecf97dcb9d17a10e1e26919 | GeoNode Compose + PostGIS/PostgreSQL + GeoServer; no deployment manifest or clean install command included. |
| osrm-cookbook | 0458794cc2989bdb7b378b84c976161504fab3f6 | Offline stdlib fixture runnable; live OSRM image, regional extract, and preprocessing not pinned/provided. |
| pelias-cookbook | d348f045dcd1cac677ff1fe1b5cff7487e3383e5 | Offline stdlib fixture runnable; live Pelias Compose/import sequence and source data are not pinned/provided. |
| pystac-cookbook | 03db443573be37e954f7b6c315dab66f99155702 | PySTAC only referenced in fleet environment; four patterns design-only. Isolated install documented; no lockfile. |
| mapproxy-cookbook | a9ec32b80ce27035ae907d22b23236d4d986521d | MapProxy 7.0.0 historical observation; isolated package install documented; all four configurations design-only. |
| qgis-resources | 5238b1d38ca3d6f452587f8d1242443e4a5c24c0 | QGIS/PyQGIS matching runtime; content CI Python 3.12 separate from QGIS runtime. Plugin profile installation steps inspected. |
| qgis-cookbook | 3f5a33989f1403131db67e7cbebb5adef6ed97e5 | QGIS 3.44.15 LTR; four patterns design-only and CI does not launch QGIS. |

### Guides added in tranche 4

All ten repositories now contain `docs/installation.md` linked from their README. Commits:
- mapserver-cookbook: `ef03b04e4011f71afc5e9dc5e617a4f2d2d6f1c9`
- geonetwork-cookbook: `ef10c8852130e22e4263cc4a2ce5292ce1f599aa`
- elasticsearch-cookbook: `a555720151e3d2d95089f57f80eb04fabd0fb78e`
- geonode-cookbook: `fa73fa0f183d197a246ed923328c43c27bea35a0`
- pystac-cookbook: `d3bda0b8394a569327d539184e046939c3bd6f6f`
- mapproxy-cookbook: `4c769440b61afe78c1b9e658ad681d1d8960f6e1`
- qgis-resources: `342643ad19a9433379bfbced57a8f6d776d7f965`
- qgis-cookbook: `9837161f1031d8993e32d4c5004549055e7a362b`
- osrm-cookbook: `8322ab27de7837b4fb0e1b56f19b74e771e98134`
- pelias-cookbook: `99db610bfda3c7547a51ec52752fe77b6335c8ba`


## Detailed findings — tranche 5 (manifest entries 41–50)

**Evidence date:** 2026-12-29. Default-branch README files and existing setup/runbook guidance were inspected. Installation guides were added and linked in all ten repositories. No software was installed, services started, workflows dispatched, models pulled, or host configuration changed.

| Repository | README blob SHA | Installation boundary |
|---|---|---|
| webodm-cookbook | 47ca50690337c4151af65ababed335da2c1ab0cd | Offline standard-library task fixture; live WebODM Compose stack and imagery pipeline not pinned or verified. |
| proxmox-ceph-operations | a07e986c43fcd317ee7f4f12ddd9cca1dedb467f | Existing Proxmox/Ceph CLIs required. Read-only scripts separate from state-changing operational runbooks; not an installer. |
| ollama-fleet-cookbook | 75a2dd1dae3cfb9629452bc302b5243e53ee8cb3 | Python 3.11+, NumPy, Bash/curl/jq; Ollama only for live operations; model synchronization excluded as mutating. |
| minio-cookbook | 2b70b02599c9c3b1ac76f2f7ae817b14374a20bd | MinIO source tag and Go toolchain described; exact Go compatibility/build output remain unverified. |
| nodered-cookbook | 0b632e9a234d16a1ece3997b6cd01a169fca4902 | Offline stdlib fixture; Node-RED 5.0.9 and optional Postgres/MQTT live integrations unverified. |
| grafana-cookbook | de1d05ac5a19f56f519eea0745e57d54b96474ac | Grafana 13.2.4; unsafe API script must not use real credentials/shared instance until fixed. |
| prometheus-cookbook | fd06c6951391432dbc7462d5e0a5f96f91cdfa83 | Prometheus 3.15.1 and windows_exporter 0.32.0; no runtime scrape/alert validation. |
| mosquitto-cookbook | da52bb72f3253627f3d1772fc386a23a4dbafbe6 | Mosquitto 2.1.2; anonymous test config must remain local-only; broker runtime not validated. |
| portainer-cookbook | 7002e8cf428bd7c0883c699bbaf5160f9fa4061a | Offline stdlib fixture; live service requires Docker host and careful Docker socket/admin security. |
| caddy-cookbook | e1846cf90146f712f37ecfe30d52b774ee7d6daa | Offline stdlib fixture; live reverse proxy and public TLS prerequisites documented; no DNS/firewall changes. |

### Guides added in tranche 5

- webodm-cookbook: `ae33b083f71256b6c080ac08a77aa45ba80e1df8`
- proxmox-ceph-operations: `737e8f6e2bd4dafb1dd7ed0c1ec6264b3177e098`
- ollama-fleet-cookbook: `57bab0d66d71b9e6aed8a65a4670fb935b21d0da`
- minio-cookbook: `cb62041c46f5d0036d4e34fa6ec57ff99ae7e4d0`
- nodered-cookbook: `7fa8e092d917c7ef4f72fb95ca600065b3cd53b6`
- grafana-cookbook: `55cc865beaabc75ae23adc5b0edc0d9a31ba732b`
- prometheus-cookbook: `4ce9bf2120d2a866324efd0e14d159c9931d5ebf`
- mosquitto-cookbook: `0cc2996035ae583a1514b24924aa13695af49d39`
- portainer-cookbook: `f84b85cd3781a7fd4a332756fae577c7a7ce8d4f`
- caddy-cookbook: `6354dbd6ec05dd156187b4db0ac9784cb76975fe`


## Detailed findings — tranche 6 (manifest entries 51–60)

**Evidence date:** 2026-12-29. Default-branch READMEs and selected dependency manifests were inspected. Installation guides were added and linked for all ten repositories. No software, services, models, databases, or workflows were executed.

| Repository | README blob SHA | Installation finding |
|---|---|---|
| authelia-cookbook | 9f1757fa60a3eb1511e259f06a45050be8aaade1 | Docker Compose + Python 3.11; pinned local Authelia/Caddy fixture includes HTTP/auth/header checks. Loopback-only, synthetic credentials. |
| uptime-kuma-cookbook | 7e08fbbd7e98dc44caa06762b8f5b5eb22584ec4 | Offline stdlib fixture; live Uptime Kuma version/Compose deployment not pinned. |
| datahub-cookbook | cd93dcb55a281409285053d6371aa342ff507028 | Offline stdlib dataset-URN fixture; live DataHub requires release-matched full stack. |
| vaultwarden-cookbook | 95178ce2c87b50ac57e8a3ba55d79b3cf5f89e75 | Synthetic SQLite/file backup drill; not Vaultwarden schema or live app recovery. |
| prefect-cookbook | 365d17565f881422ab8b2dd38c18c30b8cd5b136 | Exact Python 3.11.17 / Prefect 3.9.0 / dlt 1.31.0 / DuckDB 2.0.0 local runtime evidence; no server/worker/Postgres proof. |
| nifi-cookbook | 91b58851cbf2105640ec51fec679773bc2c50b65 | NiFi 2.12.0 and Java 21; all patterns design-only. |
| dlt-cookbook | d1466588d90a4b86393e2bfc69a8b3aa32d956df | dlt 1.31.0/Python 3.11+; examples design-only; DuckDB extra install documented, lock/runtime evidence pending. |
| dbt-cookbook | 3839374a270bc0cd180cd40d8f8a95e0c0368077 | dbt Core 1.12.6 + dbt-postgres 1.11.0; DuckDB adapter version unresolved; design-only. |
| airflow-cookbook | 4514f02c799982db11fe033397cdd85b4f359911 | Airflow 2.10.5; must use Python-version-matched constraints; service deployment pending. |
| redpanda-cookbook | afea8934e80cbad1ecd4afeced7f9c3c35f31e57 | Docker broker and rpk; no pinned deployment stack; use isolated broker and synthetic topics. |

### Guides added in tranche 6

- authelia-cookbook: `4b2baa27f95512f76f82fb02a39d49ffb0b94204`
- uptime-kuma-cookbook: `eee840db4aa86c35c1cf699cc73208a4972da5f2`
- datahub-cookbook: `c0280984151065700cfadc5856e355565bc17b59`
- vaultwarden-cookbook: `816d785348db1daf7c6aae242da4c38c10c018f1`
- prefect-cookbook: `c8c76e0f464cfa5562790c401091dafa3490edc7`
- nifi-cookbook: `3e152f8910ce832c7462c1706a432bbce18d93a0`
- dlt-cookbook: `71c2edac08b034297954c4076940ad2eeb523dcf`
- dbt-cookbook: `439d98d9deb6e677e8a064ff1dd8b7b265b78551`
- airflow-cookbook: `333a2a92f8e6d9105790d85e4ed331cf818cf413`
- redpanda-cookbook: `640cc28e35825f1b5c1f49c126bea648744be9e4`


## Detailed findings — tranche 7 (manifest entries 61–70)

**Evidence date:** 2026-12-29. The default-branch README and existing installation guide were fetched for each repository. All ten guides exist and each README links to `docs/installation.md`. Installation guide blob SHAs are recorded below. No packages were installed, services started, live scrapes/scans run, credentials used, or workflows dispatched.

| Repository | Installation guide blob SHA | Scope / evidence boundary |
|---|---|---|
| airbyte-cookbook | abf099bb0be471fce157d21dd7eb0d4f280e3b6f | Offline stdlib fixture; live Airbyte/abctl/kind and connector pipeline unverified. |
| meltano-cookbook | edd2b9408a13d70715028790d498f0ccb5b155d6 | Offline stdlib fixture; live Meltano/plugin/destination environment not pinned. |
| superset-cookbook | e0dfd6669bbed42867ba02462c43d3db8a45c74e | Offline chart fixture; live Superset deployment and datasource unverified. |
| streamlit-cookbook | 56034d989c6cca28508328ab08c0c897aa214de9 | Python 3.12.10 / Streamlit 1.66.1 historical reference; package install documented; apps pending runtime validation. |
| folium-cookbook | 12d485f9fc7580951817e166028f4c55342fd14d | Folium 0.20.0 pinned; synthetic CI matrix Python 3.11/3.12 reported; no independent local install or live basemap validation. |
| keplergl-cookbook | 0e094a77e73e25f57f9f4219964816ddb87c1eb0 | keplergl 0.3.7 + setuptools 80.9.0 compatibility pin; examples design-only. |
| plotly-cookbook | 6affdc026d02ae5be2e1cbacb5cd43323f67bb40 | Plotly 7.1.0 / Python 3.12.10 historical reference; examples design-only. |
| scrapy-cookbook | 0be9a86b305d19e0ac53109a329a6a009ddaf4e9 | Scrapy 2.19.0 pinned; bounded demo crawl and synthetic test contract; external target requires separate authorization. |
| theharvester-cookbook | 921f69611d2dfdfd8651e3ec3f637a5fecd81a10 | Offline fixture only; theHarvester 4.11.1 source install; avoid unrelated PyPI 0.0.1 stub. |
| spiderfoot-cookbook | f8a7e335b408f69f0a3c7ba415a736c58936e588 | Offline fixture only; SpiderFoot 4.0.0 live service/scan unverified; keep modules/API keys private. |

### Follow-up controls

- Keep all reconnaissance examples passive and scope-authorized; do not initiate external collection as installation verification.
- Use local disposable databases/clusters for optional live connectors and services; no fleet or production endpoints.
- The existence of an installation guide is not equivalent to a verified reproducible installation. These ten repositories remain at guide-present / runtime-evidence-pending unless existing exact-head CI evidence is explicitly identified above.


## Detailed findings — tranche 8 (manifest entries 71–80)

**Evidence date:** 2026-12-29. All ten READMEs were fetched and reviewed. Each lacked a dedicated Installation section and did not link an installation guide. Added `docs/installation.md` and linked it from the README for each repository. The guides separate offline standard-library fixture execution from optional live tools and explicitly retain authorization, privacy, and secret-handling boundaries. No binary installation, API call, active scan, username lookup, service deployment, or live data download was performed.

| Repository | Installation guide blob SHA | Guide commit |
|---|---|---|
| amass-cookbook | 0fc6ab498b18d185f00e199d773698ccad9b67cf | b979b8e808ed022c0796785d761ad6cadd4dacff |
| sherlock-cookbook | f0dc0ca3796b4934763a4bfaad63367f1389b1b5 | aad64367bee44140db3c793db575990fb1d22b5f |
| maigret-cookbook | c22485b0bcfb519cc0d78dc01d4b79d4a205133a | ea60737864b2a6c1668c9b02efd23c28ef06f4fa |
| shodan-cookbook | ccbe0cec0e45897bd787efbba5a32cbc17742146 | bc2418bb621c81c5ce817e5e59825a235a627509 |
| sentinelsat-cookbook | e87a907e3206a3f9f67adbf28268e582f5b7a646 | 75b5758a09ea55503a8c6ed9f3e54b2fffe61b72 |
| reconng-cookbook | 6d4d695813014429dcad65b3673f980f263dbba3 | 016f11a48d7abb4d7f4eefc5f5e30e2f57a159f7 |
| nuclei-cookbook | 9304a0c375bee35eb2c103ff1618c7b47d478426 | b137fa57f039665e5a427dc758b3fb9f25518489 |
| misp-cookbook | 045696e0915d528b25403e1bc991b3b3c6f7fbb1 | 0210e6b4154f473713e10da301072a21885de7c8 |
| intelowl-cookbook | 5d90d53d829376e83eb66f2ceee2897dcab56a80 | 63b6ed5fcce354cd622dc36d7c2e97820125d9af |
| snscrape-cookbook | c033f6b722cfc1a7e7534ed872d8a1303ab51a90 | 6395a192dbe883654ea97395189c1774349a22e5 |

### Safety boundary

OSINT/security tools are not treated as generic install-and-run packages. The guides distinguish offline fixtures from live collection/scanning, require exact upstream release provenance where available, prohibit secret inclusion in repositories, and keep active operations behind target-specific authorization. Installation verification does not invoke scanners or query external providers.


## Detailed findings — tranche 9 (manifest entries 81–90)

**Evidence date:** 2026-12-29. All ten READMEs were inspected. Each lacked a dedicated Installation section and installation guide. Added `docs/installation.md` and a README link for each. The guides distinguish offline fixtures from live account/session, certificate feed, DNS, registry, breach, subdomain, email, and phone-number collection. No sessions, credentials, external queries, scans, or live collection were used.

| Repository | Installation guide blob SHA | Guide commit |
|---|---|---|
| ghunt-cookbook | f1be347a59486992d5629b27d2739dd3f1310e2b | f01101182b4d9b6c51b745479454d0a2c2370e4b |
| certstream-cookbook | 53680a57e1261fae01c4e0383fca793296e8f36b | 38f89498d5bb91f8d247de893519bf6ce5fedc5a |
| dnsrecon-cookbook | a065a35236e8a466ce5844df70eb8ea3780a1aeb | bb4b2936c392ceb7b86992854ea588648c43226c |
| ipwhois-cookbook | d1f05835b804575bcd1329b2c5c8dadc0680f811 | fed208b4788aa65188c75bc402afed9e2b994084 |
| h8mail-cookbook | c0c020ab314bc2f0e8d769b0465b3397a4e08d4e | 2859dc365f86d94c193506ba4c336448b2f421e6 |
| subfinder-cookbook | 59780a12db746ca1e3207b010f23529d401d878b | da4a6424d0a5521526980bdded99d31f2cbf9064 |
| sublist3r-cookbook | 32d28bd07ec0fde8c57556b79140451b16859a5d | e17de79ec746fdeccdd5fea9d2d5f0bf00064c9e |
| holehe-cookbook | 8dd4e6086917d541690ffc6c59c9dc610a3e9008 | 16f9fb3100af9a5cd1edd259b32bad4a89504414 |
| phoneinfoga-cookbook | 3283c9c46311522459b37f58c6cc3322b5c03a55 | 973c30c69fcabc9ff7982da18b521173c18417b5 |
| blackbird-cookbook | e14dfc4c4c550e56643e623e2582d96bfba80539 | 2f9987a380ba2249de82c00c757b6c8e9afdcf91 |

### Safety boundary

Account/session, breach, username, email, phone, DNS, and subdomain intelligence tooling must remain within explicit owner authorization and platform/provider terms. Offline fixtures remain the only default runnable path. Installation verification does not authenticate sessions, access breach data, or initiate external collection.


## Detailed findings — tranche 10 (manifest entries 91–93)

**Evidence date:** 2026-12-29. All three READMEs were inspected; each lacked a dedicated Installation section and guide. Added `docs/installation.md` and linked it from each README. No Internet Archive requests, Instagram sessions, Censys API calls, or live collection were performed.

| Repository | Installation guide blob SHA | Guide commit |
|---|---|---|
| waybackpy-cookbook | 8179b3b4bc2bd76cd06fe6a7abed08f388e1ff05 | c3f4f7aafae5ba3fee5a82f206a843cbd422a99d |
| instaloader-cookbook | 75dfbfeec86fda46e0127ba356184cc39b11a633 | 5cdc96e04725ecae7553a32c4a77577541e62d2d |
| censys-cookbook | 7bf42d57cb9e1fde76446d2efeeb39b41352ddf8 | cdfac40700431ecf794a8cd53762034ae793d284 |

### Final manifest tranche

The repository manifest contains 93 cookbooks. Tranches 2–10 have now had installation guides added or verified and README links checked. The initial tranche (entries 1–10) still needs its per-repository guide/link audit and must not be treated as complete. No clean-machine installation verification has been performed across the 93-repository estate.


## Detailed findings — tranche 1 (manifest entries 1–10)

**Evidence date:** 2026-12-29. All ten READMEs were inspected. Each lacked a dedicated linked `docs/installation.md`; guides have now been added and linked. This completes guide presence and link coverage across all 93 manifest entries, but does not establish clean-machine installation success.

| Repository | Installation guide blob SHA | Guide commit |
|---|---|---|
| postgis-cookbook | 9c8ab7b6f36fb2800ea07e8f3414111b9b265837 | e414acee31cc2982708960c29cad797c3b99e263 |
| duckdb-spatial-cookbook | dab192f65f72feaa290d007cad5dec760c6b6537 | 919662fabc8eb97d3350337d5c27839e24af1279 |
| geopandas-cookbook | 7531bf4cb9a3d8e6846ed74b2af38d66fca29314 | f1a52ab3c0563a248062686fc61989244dac47e3 |
| pgrouting-cookbook | 8339817fed63a683da02c9fbef337d830d962ade | d329e52985e552dc5dbef3627e8fe17d9802d312 |
| h3-cookbook | c287938de5e01c81f646afd9a03ff032f3a15c22 | 7decb9dee84609998a55b8c4642d2f6186b0c037 |
| grass-cookbook | dd2523241911824fa4d2ec57b96ac141ca27583f | daf178f61254b06abcc99f68995aa4728a81615a |
| saga-cookbook | 5a504aac22268d004e583eeb5a9c4424b131bb5e | 320838306673bb9fcae97d5d2deb96b73324511b |
| whitebox-cookbook | f650ea7d24c1e3c1c4226284615dadf2042cb7b6 | 9ab74451b121027f52ef8e2529ea600750b13ebf |
| cloudcompare-cookbook | a7b368f24e21d4e9efb0e3c211ebb3a5a11a143b | d28e10779d1168fbef91b245777d307644a4420d |
| pgpointcloud-cookbook | 4f9d15d6dfa247e043b719e4633a5287b9b5296c | f7d574e351e1ea64e1eec72336227cfe7e38674e |

## Coverage checkpoint

- Manifest entries: 93.
- Installation guide exists and README links to it: 93/93 (confirmed by fetch/read-back in this audit).
- Clean-machine install verification: 0/93 completed by this audit.
- Runtime integration verification: varies by repository; use each row's evidence boundary and do not promote guide presence to runtime certification.
- Next phase: test clean installs in disposable isolated environments, add dependency lockfiles and OS matrices where justified, and remediate inaccurate commands/unsafe scripts before claiming reproducibility.


## Detailed findings — tranche 2 (manifest entries 11–20)

**Evidence date:** 2026-12-29. All ten READMEs and installation-guide links were checked. OSMnx, PyMuPDF, pdfplumber, GDAL, COG, GeoParquet, and PDAL guides were added; TimescaleDB, MetPy, and Earth Engine guides from the earlier pass were confirmed present and linked. No native GIS stack, PDF package, Overpass query, or database service was installed or executed during this audit.

| Repository | Installation guide blob SHA | Evidence boundary |
|---|---|---|
| osmnx-cookbook | f1e0f697a0cf05a679642fa01fbe33e2729a4f80 | Pinned offline requirements/CI; live Overpass requires approved scope. |
| timescaledb-cookbook | 16ca22571bebae7802d41e06d5bce069c945b1b8 | Offline stdlib; optional TimescaleDB/Postgres service not validated. |
| metpy-cookbook | c6be90d86cbcb67dd2c54d3c4a0a249e69a3d344 | Offline stdlib; MetPy optional and no live pattern yet. |
| earthengine-cookbook | e9f36f6bc1ade60ae0f313d0b018264a9c7f015f | Offline stdlib; Earth Engine auth/API remains user-managed and unverified. |
| pymupdf-cookbook | 4611ce10e1a5bcc5971ff40e2f362a4222bb7b2c | PyMuPDF 2.0 is confirmed official upstream release (2026-10-19); requirements pin matches release. |
| pdfplumber-cookbook | 666181f8e88da417aa84e28f52b1bed026132539 | pdfplumber 0.11.10 historical; direct dependencies and PyMuPDF label need resolution. |
| gdal-cookbook | c6c568bb186b6cad2c833898b6c9e6f406fe0b54 | System GDAL CLI/Python ABI pairing documented; cross-platform install pending. |
| cog-cookbook | 3b4db9126caf6bb6d383d32dfc3080c89ff75dcb | GDAL CLI plus optional xarray/rioxarray; serving is separate. |
| geoparquet-cookbook | 24692ef66823b62f137548c9f053a6425d079aa7 | Base/dev/cog/spark extras declared; lockfile still needed. |
| pdal-cookbook | 795278cab8f74d754abbe67e792caf3a020533ee | PDAL 2.10.0 target; no live processing or pgPointCloud validation. |


## Detailed findings — tranche 3 (manifest entries 21–30)

**Evidence date:** 2026-12-29. All ten READMEs and installation-guide links were checked. Added installation guides for Rasterio, rio-cogeo, ExifTool, STAC, geospatial-api-reference, MapLibre, GeoServer, TiTiler, pgSTAC, and Martin. No native binaries, containers, database migrations, or live API services were installed or executed.

| Repository | Installation guide blob SHA | Guide commit |
|---|---|---|
| rasterio-cookbook | 26bdb3fd9e3955471d2fe6600f6eb59ca4a5fe7d | b3b1a602bc6ae44dff2901ecf38e9ae717b38668 |
| rio-cogeo-cookbook | 44dc9d5d353e488a96fda4665d4b5bc409cca08f | a47b077b9ece6d4962149cace5edf34d4b15e7c7 |
| exiftool-cookbook | 009baa68be0c1ae16357794645ff0540ce1b654e | a58b3b3570ed515f79da8aed1df5ae9423865200 |
| stac-cookbook | 8684d3929f473a727f7f7d571b5bc00366e034de | 6beb8a9a3ba5253ede69090989dd951cadc763f6 |
| geospatial-api-reference | 1f0607d20b67fbe24755e09011940afbe6175d1d | b3436026a47f884fb9c9ca51ec7cb186ed16d62d |
| maplibre-cookbook | f8619aa026f5b1448ce90d45663fde2c585030bb | 0fe3e9fa250602f305186e74f0bf19bef34f2c9d |
| geoserver-cookbook | 697ce9d48d242139a0d45f89a6595eeb9c0a6cac | 2a43f5f541a6f6694399f4144de074a386bc2e28 |
| titiler-cookbook | f4bcee89b213312534030fae2b61044de31abe8f | 6b8ddb13a6ba31128481ae2adba6af14a315d2c7 |
| pgstac-cookbook | 027cffe953ea08cf8cbb2f46aacc8769dc3bcb59 | 0860805c7b7db68d3915684fbf28aaf18af54924 |
| martin-cookbook | 48faeb1b67cb49a4329841dd2e3239252591f563 | ad3b589ab548569665f941bb38538ddae444cc2c |


## Detailed findings — tranche 4 (manifest entries 31–40)

**Evidence date:** 2026-12-29. All ten READMEs and existing installation-guide links were checked; all ten guides are present and linked. These guides distinguish vendor-managed GIS/metadata services from offline fixtures and document version, native runtime, secret, data-rights, and private-network boundaries. No services or desktop GIS applications were installed or launched. QGIS runner workflows remain gated on independent self-hosted-runner isolation review.

| Repository | Installation guide blob SHA |
|---|---|
| mapserver-cookbook | 8503acf9abc9138b114ff5c004fce818077a2246 |
| geonetwork-cookbook | 9ef352859ca4e1467ffd0d775ce9e255bf44ecdd |
| elasticsearch-cookbook | a700be55460091b59b5d337a8be66a263fc9b67a |
| geonode-cookbook | 4e80580ef3a04bd193f16baf5059870f2762f5fe |
| osrm-cookbook | 757c90faa6dcf409abd73b1a24aa7f6dfecd29e1 |
| pelias-cookbook | 186d3b70a0e33fdb9634b8794c36d4ec29c16367 |
| pystac-cookbook | c642cd3b1a4e01e9625cf3f147ae2874b3dc16dc |
| mapproxy-cookbook | 0e4a2f743a4c1ad9161ca44acac66d311a74e2fd |
| qgis-resources | 342643ad19a9433379bfbced57a8f6d776d7f965 |
| qgis-cookbook | 8b6fba52f9da9f4887fdf176722134a0aeeba059 |


## Execution validation blockers and next gate

**Current audit environment:** Python 3.13.5 is available in the isolated working container; Docker is not installed; outbound DNS/network access to GitHub is unavailable. A read-only clone attempt failed because `github.com` could not be resolved. No package installation, container pull, vendor binary download, service startup, or live integration test was attempted.

**Do not route this phase through persistent self-hosted runners.** Their identity, isolation, workspace cleanup, and public-PR exposure controls remain unverified in the wider ZQM estate. The next validation gate requires an isolated ephemeral runner or disposable VM with controlled egress, no production secrets, no shared mounts, and no privileged host access.

Recommended execution order:

1. Offline standard-library fixtures and Python-only cookbooks using isolated virtual environments.
2. Pinned Python geospatial stacks (DuckDB, GeoPandas, H3, Rasterio, PySTAC, OSMnx, GeoParquet), recording GDAL/PROJ/GEOS/NumPy ABI details.
3. Vendor GIS binaries (QGIS, GDAL, PDAL, GRASS, SAGA, WhiteboxTools, CloudCompare, ExifTool) on OS-specific disposable images.
4. Disposable database/service stacks (PostGIS/pgRouting/pgSTAC, GeoServer, Martin, Elasticsearch, Redis/MQTT, Airbyte/Meltano, Superset, DataHub, Airflow, NiFi, MinIO, Grafana/Prometheus).
5. Authorized passive intelligence integrations only after tool/version pinning; active scanners, account/session workflows, breach lookups, and third-party data queries remain separately approved and are not routine install tests.

For every run, record repository commit, OS/distribution/architecture, runtime versions, dependency lock hashes, exact command, exit code, expected-output assertions, cleanup result, and any network/provider access. A successful package install alone is not a cookbook pass.


## Detailed findings — tranche 5 (manifest entries 41–50)

**Evidence date:** 2026-12-29. All ten README files and installation-guide links were re-read; all ten guides already existed and are linked. This tranche therefore records verification and remediation priorities rather than duplicating guide files. No binaries, Python packages, Node packages, Docker images, broker, database, inference host, or Proxmox/Ceph CLI operations were installed or executed.

| Repository | README blob SHA | Installation guide blob SHA | Classification |
|---|---|---|---|
| webodm-cookbook | a194950514424099f154e398bf490b8405df4360 | ac176b4145997eb0b65f3252e2d42f1a3a4ba731 | Offline Python fixture; live WebODM external/container service required. |
| proxmox-ceph-operations | 4746717e4258021b8d0ee822b2a92755c6b5c1b2 | ec550fcd330ee6632678707111d584febbe559e5 | Operational documentation; vendor platform already provisioned, no installer. |
| ollama-fleet-cookbook | e7470485f1db4fc0f8f410bc2560947ed18b25a0 | eeff118e7b1330192be2c8b7995476ca28a93c11 | Offline Python/RAG fixture; Ollama is optional vendor-managed service. |
| minio-cookbook | 7133c48b956ee9f03715d14b0c8fcf2fc56b507d | 0022d928f5629f82a49864c0b3e04c7d1064f84f | Source-build required for live patterns; Go toolchain unresolved. |
| nodered-cookbook | 9b05983ad1e62b1537fea0466bef5cd3e93d02d7 | 299fb33bfab897c0b6aec6edb61455c5bfe92306 | Offline Python fixture; optional Node-RED runtime. |
| grafana-cookbook | 01b17935a45fa3c17d3df8cc5dbeceb48f54b31e | a2a0d709e3c498164c151511f2628bdbb44e707a | External Grafana service; pattern 01 blocked pending credential/temp-file/TLS hardening. |
| prometheus-cookbook | d52b3ca306f616c6e5f146a66b8f9c3ea15b6de5 | 4ce9bf2120d2a866324efd0e14d159c9931d5ebf | Vendor-managed Prometheus and optional Windows exporter. |
| mosquitto-cookbook | 23f5a1afe70fc4a1b59d44ae9d30b024918d3bb1 | b552d30962bfc980979f5c3f29d4b94d8990c9aa | Vendor-managed broker/client; anonymous mode test-only. |
| portainer-cookbook | 6b7fc9db9ff15347431c5f5b7eb2d212bd1ee07d | 6c9343e7225485d918629c53972de46e9e330856 | Offline Python fixture; optional external Portainer/Docker service. |
| caddy-cookbook | 3daba2e6bb0a7403e49467fd2182a4d8671834fc | 9cabbe66d6656cf7412ebfd56eef5498d48bf62b | Offline Python fixture; optional vendor Caddy binary/proxy. |

**Safety findings:** Do not run Grafana pattern 01 until hardened. Do not run Ollama model synchronization during setup. Do not deploy WebODM, MinIO, Portainer, Mosquitto, Prometheus, Grafana, or Caddy to fleet/production hosts as part of this audit. Proxmox/Ceph read-only scripts are not installers; state-changing runbooks remain separately gated.


## Detailed findings — tranche 6 (manifest entries 51–60)

**Evidence date:** 2026-12-29. All ten README files and installation-guide links were inspected. Nine guides were already present; the Airflow guide was improved with exact POSIX and PowerShell commands using the official Airflow 2.10.5/Python 3.11 constraints URL. The Prefect guide was updated to disclose that its historical CI evidence comes from a `zqm-linux` self-hosted runner and a `pull_request` workflow trigger. No package install, container startup, broker, database, NiFi, Airflow, DataHub, or live credential flow was executed.

| Repository | README blob SHA | Installation guide blob SHA | Classification |
|---|---|---|---|
| authelia-cookbook | 88bf9be8fe76a1e10d93b5a2254132e24cfde38f | 214b588a62d07ce7a9d55b9ed1d36f3194b0d59d | Containerized local fixture; runtime test claimed in README, not re-run here. |
| uptime-kuma-cookbook | b45d827e7f107340bc2e86399da0b2b8f7233a83 | ea3eaf6309a4355e392039dd9701a9ceceb66efe | Offline Python fixture; optional external Uptime Kuma service. |
| datahub-cookbook | 83447da8670633b42cce1fbfc736b7e2f7045f27 | 8a629d605a1227137c1e4d8efbde94c3d14e446d | Offline Python fixture; full DataHub service stack optional and unpinned. |
| vaultwarden-cookbook | ca4ab0fe7610b87a22f4341bc53386b9b0a35486 | 3c7aab000dc778c20e978c0214acfebaffdcff54 | Synthetic file/SQLite recovery drill; not application-consistent Vaultwarden restore. |
| prefect-cookbook | c5858f0e96fc9676194a4f8d13399d3a2006c728 | d53171bc3e744fa674d3edb39b1f73076e4c691d | Local Prefect/dlt/DuckDB flow; self-hosted runner trust boundary unresolved. |
| nifi-cookbook | 679224e7035e935ae3540a82857f6a9a01fc04f9 | 930ba9a4e22776c8cc43f7d01c7dc0f607a26545 | Vendor-managed Java/NiFi service; optional PostGIS integration. |
| dlt-cookbook | 08a6368355385f82e1493e44678a8423190909b3 | 9efba84ee69954e9bbf35a6abd736390e50e9134 | Python package install path; adapter/lock completeness pending. |
| dbt-cookbook | 84d6720d1d77c1f4c808213304aa030800756094 | 828fc4e655c8a42e1128d00d42ccf8c34b079c4d | Python dbt Core/Postgres adapter path; DuckDB adapter unresolved. |
| airflow-cookbook | 34731f6025250a84809a7f9f5f01dfc9fdde04ae | 834c655bda5b3df1ec3240594f683dba50e95e3a | Python Airflow 2.10.5 constraints install; service/deployment unverified. |
| redpanda-cookbook | fe00ae72b7dc922df16d93049ba956951edb11f8 | dce04e9e60e6536cce5865e9383f21dbbf05aa7a | Vendor-managed/container broker; deployment not pinned or verified. |

**Runner safety:** Prefect's workflow uses `runs-on: [self-hosted, Linux, X64, zqm-linux]` and triggers on `pull_request`. Because runner isolation and public-PR trust boundaries remain unverified, do not dispatch it or rely on it as the next clean-room validation mechanism. Use local disposable environments or an independently verified ephemeral runner.


## Detailed findings — tranche 7 (manifest entries 61–70)

**Evidence date:** 2026-12-29. All ten README files and installation-guide links were inspected. The Streamlit guide now names the exact three app entrypoints and loopback launch commands. Scrapy and Folium guides now disclose their self-hosted CI runner/pull-request trust boundary. No Airbyte, Meltano, Superset, Streamlit, Kepler.gl, Plotly, Scrapy, theHarvester, or SpiderFoot package/service was installed or executed by this audit; no external target was contacted.

| Repository | README blob SHA | Installation guide blob SHA | Classification |
|---|---|---|---|
| airbyte-cookbook | 7bde424f061b27fba70de9bb61cbf07805bd6414 | abf099bb0be471fce157d21dd7eb0d4f280e3b6f | Offline Python fixture; live Airbyte/Kubernetes deployment unpinned. |
| meltano-cookbook | a9cb35da5b8e064031602ec6eebfd44bf7ace2b7 | edd2b9408a13d70715028790d498f0ccb5b155d6 | Offline Python fixture; Meltano/plugin environment unpinned. |
| superset-cookbook | 111d99a561e242dbe4ce8012269b9717d76ac6d0 | e0dfd6669bbed42867ba02462c43d3db8a45c74e | Offline Python fixture; Superset external service stack unpinned. |
| streamlit-cookbook | c06781b5814537d0ce5e6c0f79a17797c2f0668d | 22c0d80d3c7509a6b3ab015bfff7db327799fba9 | Python 3.12/Streamlit 1.66.1 local app path; examples not runtime validated. |
| folium-cookbook | 91fb4c0c6012b4433d019561dfcf802debce0836 | fad273dffce05dc8f29e2bf6a314f2737f7696d2 | Folium 0.20.0 synthetic tests; self-hosted CI runner security gate. |
| keplergl-cookbook | 8c24d0f778efb0f0f3eca0346e376731e206394d | 0e094a77e73e25f57f9f4219964816ddb87c1eb0 | keplergl 0.3.7 + setuptools 80.9.0; notebook/browser unverified. |
| plotly-cookbook | 93f2d2c0b501eee1f5d37a8c6b335a62348373e3 | 6affdc026d02ae5be2e1cbacb5cd43323f67bb40 | Plotly 7.1.0 install path; patterns design-only. |
| scrapy-cookbook | 0d784e344d650be643b094353f82bedc2bd2ad26 | af2067f37da2a027d1d9a4118cfada67048b08c2 | Scrapy 2.19.0 + PostgreSQL 15 test path; self-hosted CI runner security gate. |
| theharvester-cookbook | c183264739ed86c10175ea18623e302ecfdcf56c | 921f69611d2dfdfd8651e3ec3f637a5fecd81a10 | Offline stdlib fixture; upstream theHarvester 4.11.1 source install for passive use only. |
| spiderfoot-cookbook | aa3a4a0383dbb9f749db21ead86b1dd9ea6caf96 | f8a7e335b408f69f0a3c7ba415a736c58936e588 | Offline stdlib fixture; optional SpiderFoot 4.0.0 private service. |

**Runner safety:** Scrapy's workflow triggers on `pull_request` and runs three jobs on `[self-hosted, Linux, X64, zqm-linux]`; the PostgreSQL job starts a service container, enables destructive-test mode, uses `sudo`, adds an external apt repository and installs packages. Folium's workflow also triggers on `pull_request` on the same self-hosted runner. Neither workflow was dispatched. Runner isolation and public-PR trust boundaries remain unresolved.


## Detailed findings — tranche 8 (manifest entries 71–80)

**Evidence date:** 2026-12-29. All ten README files and installation-guide links were inspected; all ten guides already existed. The group is largely offline fixture normalization with optional OSINT/threat-intelligence tools. No binaries, templates, API keys, social accounts, Copernicus account, domains, IPs, or other live targets were queried. No MISP/IntelOwl services or containers were started.

| Repository | README blob SHA | Installation guide blob SHA | Classification |
|---|---|---|---|
| amass-cookbook | bc6fa45005cc57c042cb8f2b5d23afd420e686aa | 0fc6ab498b18d185f00e199d773698ccad9b67cf | Offline stdlib fixture; optional Amass v5.1.1 passive binary. |
| sherlock-cookbook | bb4bb00ec45965a17b4cb62eb22ec18b8289aa9f | f0dc0ca3796b4934763a4bfaad63367f1389b1b5 | Offline stdlib fixture; optional Sherlock 0.16.2. |
| maigret-cookbook | 8ed152ccc5f92364b2acf0b3da1e7fd1ea8022db | c22485b0bcfb519cc0d78dc01d4b79d4a205133a | Offline stdlib fixture; optional Maigret 0.6.6. |
| shodan-cookbook | 43d5a64563d966040f64394ff8ea3174faf4cf00 | ccbe0cec0e45897bd787efbba5a32cbc17742146 | Offline stdlib fixture; Shodan CLI 1.31.0/setuptools 80.9.0. |
| sentinelsat-cookbook | c35821e01f8b05197cc90f1ba334c15335afec68 | e87a907e3206a3f9f67adbf28268e582f5b7a646 | Offline stdlib fixture; optional sentinelsat 1.2.1 and user account. |
| reconng-cookbook | 63f57758c2798e1a8e260c3707a8f70ac05f9f64 | 6d4d695813014429dcad65b3673f980f263dbba3 | Offline stdlib fixture; Recon-ng release/dependencies unresolved. |
| nuclei-cookbook | cfd6d075df398415e34214a5018eea60371fd2ce | 9304a0c375bee35eb2c103ff1618c7b47d478426 | Offline stdlib fixture; optional Nuclei binary/templates; active scans separately authorized. |
| misp-cookbook | 8c5f0ba9d085dff0bc6966f5bbfa81a1230e1f11 | 045696e0915d528b25403e1bc991b3b3c6f7fbb1 | Offline stdlib fixture; private Docker deployment has unresolved secrets/patch compatibility. |
| intelowl-cookbook | 03d453de9fa61fd183ae03c9aa63647490fcc943 | 5d90d53d829376e83eb66f2ceee2897dcab56a80 | Offline stdlib fixture; optional IntelOwl service/analyzers unpinned. |
| snscrape-cookbook | 7a69fa1ead9bba10d58cdc40c4f8fdfe0a6d7f30 | c033f6b722cfc1a7e7534ed872d8a1303ab51a90 | Offline stdlib fixture; upstream snscrape release/platform compatibility unresolved. |

**Operational boundary:** These installation guides do not authorize reconnaissance, vulnerability scanning, social-account lookups, third-party API calls, or downloads. The next validation step for these tools is binary/package provenance and version checks only, without running modules, templates, scans, or external queries. MISP/IntelOwl require exact image/service/secret contracts before a disposable service can be considered.


## Detailed findings — tranche 9 (manifest entries 81–90)

**Evidence date:** 2026-12-29. All ten README files and installation-guide links were inspected; all ten guides already existed. These repositories largely normalize offline fixtures and document optional account-, identity-, DNS-, breach-, and social-platform tooling. No Google session, user identity, email, phone number, IP, domain, social username, API key, certificate stream, DNS request, breach lookup, or external service was accessed. No OSINT tool was installed or run.

| Repository | README blob SHA | Installation guide blob SHA | Classification |
|---|---|---|---|
| ghunt-cookbook | c001e9b9d1bb023aede708e15487e493ccbb8684 | f1be347a59486992d5629b27d2739dd3f1310e2b | Offline stdlib fixture; GHunt optional and session-gated. |
| certstream-cookbook | 8c0d67abf412de50234b01ef074347c9e09c1190 | 53680a57e1261fae01c4e0383fca793296e8f36b | Offline stdlib fixture; client package/version unresolved. |
| dnsrecon-cookbook | 6fe85de0f1a55ed8d9ef802ff69ec55bffa297a3 | a065a35236e8a466ce5844df70eb8ea3780a1aeb | Offline stdlib fixture; DNSRecon version/deps unresolved. |
| ipwhois-cookbook | a1f5476e0245f01d32fa187dc63094296f1047b6 | d1f05835b804575bcd1329b2c5c8dadc0680f811 | Offline stdlib fixture; optional ipwhois version unresolved. |
| h8mail-cookbook | 8072ac58571319b972edd4ea4290a536e748d7d5 | c0c020ab314bc2f0e8d769b0465b3397a4e08d4e | Offline synthetic breach fixture; live provider access sensitive and unverified. |
| subfinder-cookbook | 0c15707cb775875249513080e2e3969340e6e236 | 59780a12db746ca1e3207b010f23529d401d878b | Offline stdlib fixture; optional Subfinder binary/provider integrations. |
| sublist3r-cookbook | cc6ef7438a9b7e1e90cd967651642748fcd2a8a0 | 32d28bd07ec0fde8c57556b79140451b16859a5d | Offline stdlib fixture; legacy upstream dependency compatibility unresolved. |
| holehe-cookbook | ece9580f91cf98091a7d7f40ab15ebafd71ce217 | 8dd4e6086917d541690ffc6c59c9dc610a3e9008 | Offline stdlib fixture; optional personal-account association checks. |
| phoneinfoga-cookbook | 006b723723038b45475f8dc10b936ece5817bb92 | 3283c9c46311522459b37f58c6cc3322b5c03a55 | Offline stdlib fixture; optional OS/architecture-specific binary. |
| blackbird-cookbook | df7cbb2e403a27348a476f22150436cc9e4635bd | e14dfc4c4c550e56643e623e2582d96bfba80539 | Offline stdlib fixture; optional username-search tool. |

**Operational boundary:** Installation documentation is not authorization to investigate an account, username, phone number, email address, IP, or domain. Future live integrations require explicit scope, provider terms, rate limits, privacy/retention controls, and user-managed credentials. Keep the offline fixture path the default.


## Detailed findings — tranche 10 (manifest entries 91–93)

**Evidence date:** 2026-12-29. All three README files and installation-guide links were inspected; all three guides already existed. No Internet Archive URL was queried or submitted, no Instagram session/account was accessed, and no Censys API key or host query was used.

| Repository | README blob SHA | Installation guide blob SHA | Classification |
|---|---|---|---|
| waybackpy-cookbook | 7ed72e066601010404b6a0e0397accdfe1d01c6c | 8179b3b4bc2bd76cd06fe6a7abed08f388e1ff05 | Offline stdlib fixture; optional waybackpy API package unpinned. |
| instaloader-cookbook | 273b5d9df19e35a8e63234c110857b58a6ae8d9f | 75dfbfeec86fda46e0127ba356184cc39b11a633 | Offline stdlib fixture; optional Instaloader, session-gated. |
| censys-cookbook | 001579dce1a22f358cd1a831e8b1e9d4bcdec573 | 7bf42d57cb9e1fde76446d2efeeb39b41352ddf8 | Offline stdlib fixture; optional Censys CLI/API, exact package unresolved. |

## Manifest-wide first-pass audit completion

**First-pass source review complete: 93/93 repositories.** Every manifest entry has a README Installation section linked to `docs/installation.md`, and the audit register contains one unique row per repository. This is documentation coverage and source review only. It does not mean every upstream tool is installed, every external service is provisioned, or every example has passed a clean-machine test.

**Clean-machine installation verification remains 0/93 in this audit.** Existing repository CI evidence is reported only with its actual scope; self-hosted-runner workflows identified in this register remain blocked from dispatch pending isolation and pull-request trust-boundary review.

The remaining program is now dependency remediation and controlled validation: resolve version/lockfile gaps, harden unsafe examples, and execute only in isolated ephemeral environments. Do not use persistent ZQM hosts, production data, production credentials, or live third-party targets as install-test fixtures.


## Dependency remediation — first changes

**Evidence date:** 2026-12-29. The first targeted dependency remediation addressed the COG xarray example and PDF dependency ambiguity.

- `cog-cookbook`: added `requirements-xarray.txt` containing direct xarray/rioxarray requirements; updated README and installation guide to use it and verify imports. The requirements are intentionally unpinned pending a tested compatibility matrix. GDAL CLI remains an OS/vendor prerequisite. No package installation was run.
- `pymupdf-cookbook`: **RETRACTED** the earlier incorrect claim that PyMuPDF 2.0 was unverified. Upstream release evidence confirms the official PyMuPDF 2.0 release on 2026-10-19; the existing `pymupdf==2.0` requirements pin is valid. README now identifies the release correctly. No package install was run.
- `pdfplumber-cookbook`: pandas is a direct cookbook dependency for DataFrame examples and is explicitly listed in `requirements.txt`; it remains unpinned. The `pymupdf==2.0` pin is valid and matches the official 2026-10-19 upstream release. README and installation guide now state this accurately.

These are documentation/manifest corrections only. They do not establish runtime success; the clean-install count remains 0/93.


## Dependency remediation — source-derived toolchain corrections

- `minio-cookbook`: inspected the official upstream `minio/minio` `go.mod` at tag `RELEASE.2025-10-15T17-29-55Z` (blob `a957085237fdcff2cebd3640703dfa237a146d7f`). It declares `go 1.24.0` and `toolchain go1.24.8`. Updated the cookbook README, installation guide and pattern runbook to specify Go 1.24.8; identify Git/curl/Bash/Unix utility prerequisites; clarify that Windows requires WSL2/Git Bash rather than native PowerShell; and document the required disposable MinIO root credentials and loopback readiness/cleanup behavior. The build itself was not run.
- `cog-cookbook`: added `requirements-xarray.txt` for the direct xarray/rioxarray imports in Example 04 and aligned README/installation commands. Versions remain unpinned pending tested compatibility.
- `pymupdf-cookbook` and `pdfplumber-cookbook`: pandas remains an explicit direct dependency in pdfplumber's requirements; PyMuPDF 2.0 is an official upstream release and the existing exact pin is valid. See the correction entry below.

No clean-machine installs or package-resolution tests were executed; the 0/93 validation status is unchanged.


## PDF dependency resolution — upstream verification

The historical “PyMuPDF 2.0” fleet reference is a valid upstream release, not an invalid version label. The official PyMuPDF release page records version 2.0, and PyPI lists the `pymupdf==2.0` distribution with Python >=3.11. The PyMuPDF 2.0 release notes identify wheels for Windows, Linux and macOS. Updated both PDF cookbooks accordingly:

- `pymupdf-cookbook`: added `requirements.txt` pinning `pymupdf==2.0`, and exact Python 3.12 POSIX/PowerShell installation and example commands.
- `pdfplumber-cookbook`: added `requirements.txt` declaring `pdfplumber==0.11.10`, `pymupdf==2.0`, and pandas; updated installation commands and import/version checks. pandas remains unpinned, so lockfile work remains.
- Both guides now disclose PyMuPDF/MuPDF's AGPL-3.0 or commercial licensing. This must be reviewed before bundling or using the dependency in a proprietary distribution.

Sources: [official PyMuPDF release](https://github.com/pymupdf/PyMuPDF/releases), [PyPI PyMuPDF 2.0](https://pypi.org/project/pymupdf/2.0/), [PyMuPDF changelog](https://pymupdf.readthedocs.io/en/latest/changes.html).

No packages were installed and no PDF examples were executed; the clean-install count remains 0/93.


## Dependency remediation — Python visualization and API tools

- `streamlit-cookbook`: added `requirements.txt` with `streamlit==1.66.1` and direct `pandas` dependency; updated installation guide to use the file and exact local app entrypoints. pandas remains unpinned.
- `plotly-cookbook`: added `requirements.txt` pinning `plotly==7.1.0`; guide now installs from the manifest.
- `keplergl-cookbook`: added `requirements.txt` pinning `setuptools==80.9.0` and `keplergl==0.3.7`; guide now installs from the manifest.
- `shodan-cookbook`: added optional `requirements-live.txt` pinning `setuptools==80.9.0` and `shodan==1.31.0`; offline fixture remains dependency-free and the guide explicitly separates optional live CLI setup.

No package resolver, install, notebook render, browser test, or API request was executed. These manifests improve dependency declaration but do not constitute clean-install proof.


- `dbt-cookbook`: added `requirements-postgres.txt` pinning the documented dbt Core 1.12.6 and dbt-postgres 1.11.0 pair; both POSIX and PowerShell install commands now use that manifest. The DuckDB adapter remains intentionally unresolved pending a compatible exact release.


## Dependency remediation — GDAL Python runtime

- `gdal-cookbook`: the Python integration imports both `osgeo.gdal` and NumPy, but the documented apt install omitted NumPy and did not clearly tie Python execution to the distro interpreter. Updated README and installation guide to install `gdal-bin`, `python3-gdal`, and `python3-numpy` together; target Ubuntu 24.04+ for the documented Python 3.11+ baseline; use the same system `python3`; and verify the GDAL binding import/version and NumPy import before running the example. The guide explicitly warns against mixing apt GDAL bindings with unrelated pip wheels because of native ABI compatibility. No package install or example execution was performed.

**CI safety note:** this repository's configured workflow uses the persistent `zqm-linux` self-hosted runner and executes `apt-get update/install` (with sudo when not root). It was not dispatched. Treat this as a host-mutation risk until runner isolation is independently verified; a future isolated runner/container should provision GDAL inside a disposable image rather than modifying a shared host.


## Dependency remediation — QGIS desktop/PyQGIS installation

- `qgis-cookbook`: replaced a generic download-page pointer with platform-specific official installation routes: Windows OSGeo4W (`qgis-ltr`) or standalone LTR, macOS signed/notarized LTR DMG, and distribution-specific Linux packages. Added in-application PyQGIS and Processing import/version checks, projection-grid caveats, and explicit prohibition on treating PyPI `qgis` as a replacement for bundled PyQGIS. The README distinguishes the historical fleet observation (3.44.15) from the current upstream LTR point release (3.44.16 on 2026-12-29). All four patterns remain design-only; no QGIS install or runtime check was performed.


## Dependency remediation — GeoParquet optional integrations

- `geoparquet-cookbook`: corrected the README's DuckDB prerequisite to match the exact `duckdb==1.5.6` project pin; corrected the COG extra quickstart to invoke the actual `examples/01-cog-creation/run.py` entry point; added Java 17+, `JAVA_HOME`, and `spark-submit` checks for the PySpark extra; and documented that DuckDB's Spatial and H3 extensions are downloaded by `INSTALL` at first use, requiring outbound network access separate from Python package installation. The installation guide now separates base/dev, COG, Spark, and DuckDB extension requirements. No lockfile exists and no package/extension installation or integration test was run.


## Dependency remediation — PDAL native runtime and database plugin

- `pdal-cookbook`: added an explicit isolated Conda-Forge installation path for native PDAL (`python=3.11 pdal=2.10.2`) and a separate optional `libpdal-pgpointcloud=2.10.2` install for pattern 04. The guide distinguishes the cookbook's historical 2.10.0 compatibility target from upstream's current 2.10.2 release, requires checking the actual driver list, warns that LAZ codec support is build-dependent, and states that PDAL itself does not provision PostgreSQL/PostGIS/pgPointCloud. It also identifies pattern 04 as a database write and restricts it to a disposable target with synthetic data. No install, pipeline, codec, or database operation was run.


## Dependency remediation — GeoServer runtime stack

- `geoserver-cookbook`: documented Java 17/21 (GeoServer 2.28.x requirement), exact GeoServer 2.28.6/PostgreSQL 16/PostGIS 3.5 integration-test matrix, OS-specific official installer guidance, PostGIS extension creation, standard-library-only Python publisher/tests, and the full environment-variable contract. The guide explicitly distinguishes GeoServer 2.28.6 maintenance/test target from GeoServer 3.0.3 current stable production release, and warns that 3.0.x compatibility is not proven by 2.28.6 tests. It identifies that the PostGIS endpoint must be reachable from the GeoServer host/container and that the publisher creates workspace/datastore/feature-type resources. No services were started and no publication was performed.


## Dependency remediation — rio-cogeo native/Python stack

- `rio-cogeo-cookbook`: converted the guide from “select an exact release” into copyable Linux/macOS and Windows PowerShell virtual-environment instructions pinned to the recorded fleet target `rio-cogeo==7.0.4`. Read the upstream 7.0.4 `pyproject.toml` and recorded its declared dependency set: Rasterio >=1.3.3, Morecantile >=5.0,<8.0, Pydantic 2.x, and Click. The guide recommends Python 3.12+ for the current Rasterio 1.5+ stack, records its GDAL 3.8+ requirement, prohibits mixing a separate pip GDAL install, and explains that wheels may not include every optional GDAL driver. No install or COG operation was run.


## Dependency remediation — PDAL and pgPointCloud safety boundary

- `pdal-cookbook`: expanded installation documentation to identify Python 3/Bash requirements, the per-pattern PDAL drivers, mandatory LAZ codec capability for pattern 02, and the separate `writers.pgpointcloud` requirement for pattern 04. Added a hard safety gate: pattern 04 writes to the configured database and must only target a disposable PostgreSQL/PostGIS/pgPointCloud instance with a least-privilege role and throwaway schema/table. Documented that the script does not validate target disposability, table emptiness, patch counts, or repeat-run semantics, and temporarily writes credentials into a generated JSON file in its private temporary directory. Updated README prerequisites accordingly. No package install, PDAL execution, LAZ test, or database connection was attempted.


## Dependency remediation — TiTiler package identity and runtime

- `titiler-cookbook`: inspected official upstream `developmentseed/titiler@v0.25.0` package metadata. The installable application distribution is `titiler-application`, not an unspecified generic `titiler` package; its `server` extra supplies Uvicorn. The application pins its TiTiler core/extensions/mosaic packages to 0.25.0; core declares Rasterio, FastAPI and rio-tiler dependency ranges. Updated the cookbook installation guide with a Python 3.11+ venv, `titiler-application[server]==0.25.0`, explicit Rasterio for sample COG generation, `pip check`, import verification, loopback-only Uvicorn startup, health/docs checks, and per-pattern pgSTAC dependencies. Added SSRF/remote-asset and catalog-write safety boundaries. Updated README prerequisites. No package install, server startup, endpoint call, or catalog write was performed.


## Evidence correction — PyMuPDF 2.0 release

**Correction date:** 2026-12-29. A prior audit note incorrectly described PyMuPDF 2.0 as an unresolved/nonexistent package version and recommended against the existing pin. That statement was wrong and is retracted. The official `pymupdf/PyMuPDF` upstream release page and announcement identify **PyMuPDF-2.0**, released 2026-10-19; the official PyPI project exposes version 2.0. The cookbook's existing `pymupdf==2.0` requirement is valid. Updated `pymupdf-cookbook` and `pdfplumber-cookbook` READMEs and the pdfplumber installation guide to state this accurately. No dependency version was changed and no installation was performed.

Source evidence: https://github.com/pymupdf/PyMuPDF/releases/tag/2.0 ; https://github.com/pymupdf/PyMuPDF/discussions/5191 ; https://pypi.org/project/pymupdf/2.0/ .


## PDF dependency follow-through — pandas and pdfplumber release alignment

- `pdfplumber-cookbook`: pinned its direct pandas dependency to `pandas==3.1.2`, the current upstream stable release on 2026-12-29; pandas upstream metadata supports Python >=3.11. Updated README and installation guide. This pins the direct dependency but does not constitute a complete transitive lock or a tested environment.
- Verified upstream `jsvine/pdfplumber@v0.11.10` requirements: `pdfminer.six==20260107`, `Pillow>=12.2.0`, and `pypdfium2>=5.9.0`. A newer `v0.11.11` release exists (2026-11-20) and raises Pillow and pypdfium2 minimums; the cookbook remains pinned to 0.11.10 pending clean environment and example validation rather than upgrading automatically.
- PyMuPDF 2.0 remains the verified official upstream release and exact dependency pin in both PDF cookbooks. No version substitution was made.

No dependency installation, package resolver, or example execution was performed. The pandas pin is source-supported but runtime-unverified.


## Raster and catalog dependency follow-through — 2026-12-29

- `rasterio-cookbook`: aligned `requirements-test.txt` with upstream runtime compatibility. Python 3.11 resolves Rasterio 1.4.x; Python 3.12+ resolves Rasterio 1.5.x. Rasterio 1.5+ requires Python >=3.12, NumPy >=2, and GDAL >=3.8. This preserves the existing Python 3.11 self-hosted CI configuration without silently allowing it to request an incompatible Rasterio 1.5 release. No CI was dispatched and no environment was installed.
- `rio-cogeo-cookbook`: verified the 7.0.4 upstream package metadata (Python >=3.11; declared Rasterio >=1.3.3, Morecantile >=5,<8, Pydantic 2.x, Click). The documented Rasterio 1.5+ runtime path therefore uses Python 3.12+ and its GDAL/NumPy requirements. The cookbook package itself is not restricted to Python 3.12.
- `pgstac-cookbook`: official PyPI metadata shows pypgstac 0.10.3 released 2026-12-15, newer than the cookbook's pinned 0.10.0. Do not upgrade automatically: the installed SQL migration target, API client compatibility, and CI test evidence need validation first. Official PgSTAC documentation requires PostgreSQL >=13, PostGIS >=3, and btree_gist; PostGIS must be installed in the `public` schema. Migration docs also describe unaccent. The cookbook migration script now uses one `PG*` connection configuration for both `pypgstac` and `psql`, removing the prior possibility that `DATABASE_URL` verification could target a different database than the migration. It requires `PGSTAC_CONFIRM_TARGET` to match `PGHOST:PGPORT/PGDATABASE` before applying migrations. This is an explicit operator guard, not proof that the target is disposable.

No package installs, database migrations, CI runs, or example executions were performed.



## OGC server version and platform review — 2026-12-29

- `geoserver-cookbook`: upstream release pages confirm GeoServer 3.0.3 (2026-12-16) is the current stable production recommendation; 2.28.6 remains the maintenance line. The 2.28.6 release notes identify it as a security maintenance release. Keep the cookbook's 2.28.6/PostgreSQL 16/PostGIS 3.5 combination as an integration reproduction target, not a new-production recommendation. GeoServer 3.0.3 compatibility, extension availability, data-directory upgrade, and API behavior remain untested. Java 17/21 are the documented LTS runtimes for both branches.
- `mapserver-cookbook`: installation guide distinguishes Windows MS4W from Linux distribution packages and correctly requires recording actual `mapserv`, `map2img`, and GDAL versions rather than inferring the bundled MapServer version from MS4W's release number. The local synthetic render is not an HTTP WMS or Windows service test; no install performed.

No service was started, no live data published, and no CI dispatched.


## Local database and tile-service safety remediation — 2026-12-29

- `pgrouting-cookbook`: static review found the Compose demo published PostgreSQL on all host interfaces at port 5432 and committed the fixed `gis/gis` credential pair. Draft PR [#43](https://github.com/ZQM-Computing/pgrouting-cookbook/pull/43) changes the default host binding to `127.0.0.1:54330`, requires a unique `PGROUTING_PASSWORD` in an ignored local `.env`, adds `.env.example` and a PostgreSQL readiness healthcheck, and aligns setup docs. The PR is open and unmerged. No container or SQL example was run.
- `martin-cookbook`: static review found `tests/smoke-test.sh` used Docker host networking and bound Martin to `0.0.0.0:13000`, while the docs described a loopback endpoint. Draft PR [#6](https://github.com/ZQM-Computing/martin-cookbook/pull/6) changes the listener to `127.0.0.1:13000` and aligns README/installation guidance. Host networking remains for disposable database reachability. The PR is open and unmerged. No container, database, or endpoint was started.
- Both repositories' relevant CI workflows target persistent self-hosted `zqm-linux` runners. No workflow was dispatched; runner isolation remains unverified.

These are static source findings and proposed corrections, not evidence of a successful local deployment or a verified fix in the default branch. The PRs must be reviewed and merged before the default-branch behavior changes.


## MapProxy smoke-script reliability remediation — 2026-12-29

- `mapproxy-cookbook`: static review found the example scripts used only `set -u`, did not fail when the server-readiness loop expired, used curl without HTTP failure enforcement, and could print success even when the expected capabilities layer was absent. The seed dry-run pipeline used `head`, which could mask the upstream command's failure status.
- Draft PR [#2](https://github.com/ZQM-Computing/mapproxy-cookbook/pull/2) adds a shared fail-closed smoke helper, loopback-only binding, startup/process readiness checks, HTTP and expected-layer assertions, temporary log cleanup, strict seed dry-run handling, and corresponding installation documentation.
- The PR is open and unmerged. All changes were read back from the branch and statically inspected. No MapProxy package was installed, no WMS source was contacted, no server was started, and no tile seeding occurred.


## PostGIS database authentication and destructive-run guard — 2026-12-29

- `postgis-cookbook`: Compose used PostgreSQL trust authentication, which allowed passwordless peers on the Compose network despite loopback-only host publication. The example runner executes `TRUNCATE ... RESTART IDENTITY CASCADE` against the synthetic demo tables, and `make reset` removes Compose volumes without a confirmation guard.
- Draft PR [#57](https://github.com/ZQM-Computing/postgis-cookbook/pull/57) requires a unique local password via ignored `.env`, adds an example environment template, requires an explicit destructive-run acknowledgement, guards volume removal, and updates CI to generate a disposable password and acknowledge the fixture reload.
- The PR is open and unmerged. Changed files were read back and statically checked. No Compose validation, container pull/start, database operation, SQL execution, or CI dispatch was performed. The workflow targets a persistent self-hosted runner whose isolation remains unverified.

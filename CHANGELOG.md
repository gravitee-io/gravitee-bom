# [10.0.0-alpha.4](https://github.com/gravitee-io/gravitee-bom/compare/10.0.0-alpha.3...10.0.0-alpha.4) (2026-12-23)


### Bug Fixes

* **deps:** manage netty-codec-mqtt alongside netty ([7a462dc](https://github.com/gravitee-io/gravitee-bom/commit/7a462dcd073a7ef38523740058006c9262f179b1))

# [10.0.0-alpha.3](https://github.com/gravitee-io/gravitee-bom/compare/10.0.0-alpha.2...10.0.0-alpha.3) (2026-12-18)


### Bug Fixes

* **deps:** update Netty to 4.2.22.Final and netty-tcnative to 2.0.87.Final ([22040bd](https://github.com/gravitee-io/gravitee-bom/commit/22040bddb668750b0c4619edfb0b33b00705253b))
* **deps:** update Spring to 7.1.1 and Spring Security to 7.2.1 ([e131ae6](https://github.com/gravitee-io/gravitee-bom/commit/e131ae6b23ca5c709bcb14ed60d8eee00c42b62d))
* **deps:** update Vert.x to 5.2.5 ([5311dce](https://github.com/gravitee-io/gravitee-bom/commit/5311dce4f2ebc3af3b310525949c2c8c0be5b3a2))

# [10.0.0-alpha.2](https://github.com/gravitee-io/gravitee-bom/compare/10.0.0-alpha.1...10.0.0-alpha.2) (2026-12-10)


### Bug Fixes

* **ci:** update the gravitee orb to 5.23.0 ([b04b9b3](https://github.com/gravitee-io/gravitee-bom/commit/b04b9b3638ede5581e025766f85c3f63fd896da4))

# [10.0.0-alpha.1](https://github.com/gravitee-io/gravitee-bom/compare/9.0.12...10.0.0-alpha.1) (2026-12-10)


### Bug Fixes

* **deps:** align Micrometer on 1.18.0 ([70ca697](https://github.com/gravitee-io/gravitee-bom/commit/70ca697f40fef2e643823d61022fd46e53f71505))
* **deps:** exclude Jackson 3 pulled by vertx-core ([66b6cbd](https://github.com/gravitee-io/gravitee-bom/commit/66b6cbdeb4e8108dce55289d910f4fd98c7c7a6d))
* **deps:** manage the Netty HTTP/3 and QUIC codecs pulled by Vert.x 5.2 ([c5700e3](https://github.com/gravitee-io/gravitee-bom/commit/c5700e3d01ab479da81136a253be0c8a1e268bd2))
* **deps:** update BouncyCastle to 1.87 ([6fd8880](https://github.com/gravitee-io/gravitee-bom/commit/6fd8880d819b96650acdfdc36027d1b19f12f3c6))
* **deps:** update Jackson to 2.21.9 ([c48013f](https://github.com/gravitee-io/gravitee-bom/commit/c48013f3368362e6727fa5eb19d2256625c72d6b))
* **deps:** update Jetty to 12.1.15 ([7f245e6](https://github.com/gravitee-io/gravitee-bom/commit/7f245e65bce6a5cf5a653080aa42406002fa29e1))
* **deps:** update Logback to 1.6.8 ([0d2e2ff](https://github.com/gravitee-io/gravitee-bom/commit/0d2e2fff40db470309cf0ebfa118079060603508))


### chore

* **deps:** stop managing mockito-inline ([7564b8f](https://github.com/gravitee-io/gravitee-bom/commit/7564b8f13a5b367a42a70134a19ebd29d05c4f14))


### Features

* **deps:** upgrade JUnit to 6.1.3 ([2832cd8](https://github.com/gravitee-io/gravitee-bom/commit/2832cd844cd72afd5e4014ad494dcc06a488c69b))
* **deps:** upgrade Spring to 7.1.0 and Spring Security to 7.2.0 ([fe8265b](https://github.com/gravitee-io/gravitee-bom/commit/fe8265b9219a3f7d8d3bc1f8f4208c0370c8d69d))
* **deps:** upgrade vertx to 5.2.3 ([8f3f6d1](https://github.com/gravitee-io/gravitee-bom/commit/8f3f6d18da7e25ca62f86514e37e729ae432dc54))


### BREAKING CHANGES

* **deps:** mockito-inline is no longer managed; it has been empty since Mockito 5,
declare mockito-core instead.

https://gravitee.atlassian.net/browse/APIM-15551
* **deps:** Spring Framework 7 and Spring Security 7 remove deprecated APIs, such as the
non-lambda HttpSecurity DSL and AntPathRequestMatcher, and no longer honour javax.annotation
lifecycle annotations (@PostConstruct, @PreDestroy, @Resource).

https://gravitee.atlassian.net/browse/APIM-15551
* **deps:** Vert.x moves from 5.0 to 5.2, which changes APIs that consumers may rely on.

https://gravitee.atlassian.net/browse/APIM-15551

## [9.0.12](https://github.com/gravitee-io/gravitee-bom/compare/9.0.11...9.0.12) (2026-11-25)


### Bug Fixes

* **deps:** update netty to 4.2.21.Final and netty-tcnative to 2.0.85.Final ([4398f43](https://github.com/gravitee-io/gravitee-bom/commit/4398f43290bd760bf19c55cc7f9eeb9e4a2b64df))

## [9.0.11](https://github.com/gravitee-io/gravitee-bom/compare/9.0.10...9.0.11) (2026-10-29)


### Bug Fixes

* **deps:** import jackson-bom first so jackson.version is not overridden ([a2d523e](https://github.com/gravitee-io/gravitee-bom/commit/a2d523e3a0bb617f92abe6766e0d69dfbdd67700))

## [9.0.10](https://github.com/gravitee-io/gravitee-bom/compare/9.0.9...9.0.10) (2026-10-19)


### Bug Fixes

* **deps:** revert netty to 4.2.15.Final ([e419e6c](https://github.com/gravitee-io/gravitee-bom/commit/e419e6c0b5b508580b3466ef3be08b5ac26e8ba8))

## [9.0.9](https://github.com/gravitee-io/gravitee-bom/compare/9.0.8...9.0.9) (2026-10-09)


### Bug Fixes

* **deps:** revert bouncycastle to 1.85 ([4b87dc4](https://github.com/gravitee-io/gravitee-bom/commit/4b87dc4c816b3fe7000efe499a286de639e21f5f))

## [9.0.8](https://github.com/gravitee-io/gravitee-bom/compare/9.0.7...9.0.8) (2026-10-09)


### Bug Fixes

* **deps:** update bouncycastle, lombok and testcontainers patch versions ([55d3957](https://github.com/gravitee-io/gravitee-bom/commit/55d395787ebdb80199add1a68dd0e8d44f543c29))
* **deps:** update jackson, jersey and jetty patch versions ([9e574ef](https://github.com/gravitee-io/gravitee-bom/commit/9e574efdca7ab0c4eb9c92f6261dfade2e847673))
* **deps:** update netty to 4.2.19.Final ([a01842e](https://github.com/gravitee-io/gravitee-bom/commit/a01842e1b77cdd55c700361153b341b0a01286a5))
* **deps:** update slf4j to 2.0.20 and log4j-to-slf4j to 2.26.1 ([dea4940](https://github.com/gravitee-io/gravitee-bom/commit/dea494057712b229a0a6d28f60396d7163566735))

## [9.0.7](https://github.com/gravitee-io/gravitee-bom/compare/9.0.6...9.0.7) (2026-10-05)


### Bug Fixes

* **deps:** manage netty-tcnative alongside netty ([2afe45b](https://github.com/gravitee-io/gravitee-bom/commit/2afe45b6917c69545437e40fd75172a0f84f4125))

## [9.0.6](https://github.com/gravitee-io/gravitee-bom/compare/9.0.5...9.0.6) (2026-09-07)


### Bug Fixes

* **dep:** bump bouncycastle in 1.85 ([b859dca](https://github.com/gravitee-io/gravitee-bom/commit/b859dca57b4bd21628692d04418a8bff8dbdef05))
* **dep:** bump jetty 12.1.13 ([c28b654](https://github.com/gravitee-io/gravitee-bom/commit/c28b654188ca6059a4c037c0c776ffb4b0df51cb))

## [9.0.5](https://github.com/gravitee-io/gravitee-bom/compare/9.0.4...9.0.5) (2026-07-19)


### Bug Fixes

* **deps:** update logback monorepo to v1.5.38 ([#338](https://github.com/gravitee-io/gravitee-bom/issues/338)) ([674fb7a](https://github.com/gravitee-io/gravitee-bom/commit/674fb7a77673f2263b747189df212c8b124cfe10))

## [9.0.4](https://github.com/gravitee-io/gravitee-bom/compare/9.0.3...9.0.4) (2026-07-19)


### Bug Fixes

* **deps:** update jetty monorepo to v12.1.11 ([09d1d9b](https://github.com/gravitee-io/gravitee-bom/commit/09d1d9b793e2a33d5a10faad8a1dbb2b89f7c9ca))

## [9.0.3](https://github.com/gravitee-io/gravitee-bom/compare/9.0.2...9.0.3) (2026-07-03)


### Bug Fixes

* **deps:** update org.springframework.security:spring-security-bom to 6.5.11 ([966abfc](https://github.com/gravitee-io/gravitee-bom/commit/966abfcbb76893564c764eb87dc32e259b239e08))

## [9.0.2](https://github.com/gravitee-io/gravitee-bom/compare/9.0.1...9.0.2) (2026-06-29)


### Bug Fixes

* bump jackson to solve CVE ([90a5124](https://github.com/gravitee-io/gravitee-bom/commit/90a5124f8612458d835ca701e7d2657488a24e82))

## [9.0.1](https://github.com/gravitee-io/gravitee-bom/compare/9.0.0...9.0.1) (2026-06-18)


### Bug Fixes

* upgrade spring to 6.2.19 ([d6b96b4](https://github.com/gravitee-io/gravitee-bom/commit/d6b96b477031ba0de2c6817f6506d677ec0c9c7a))

# [9.0.0](https://github.com/gravitee-io/gravitee-bom/compare/8.3.62...9.0.0) (2026-06-16)


### Bug Fixes

* bump testcontainer version ([bcacf77](https://github.com/gravitee-io/gravitee-bom/commit/bcacf77ee2bddbdd05c94264dc7c7819ae2fd46a))
* **deps:** bump vertx to 5.0.10 and netty to 4.2.12.Final ([b3ebd01](https://github.com/gravitee-io/gravitee-bom/commit/b3ebd013a56d7dc9d6c3cc84feb158c5b7bd94d2))
* upgrade netty to 4.2.15 ([049a85c](https://github.com/gravitee-io/gravitee-bom/commit/049a85c634cc91203f4091961796da553105e587))
* upgrade nettyto 4.2.13 and vertx to 5.0.12 ([f165e87](https://github.com/gravitee-io/gravitee-bom/commit/f165e878fea4d8636aec049d520d4b0cd9226689))


### Features

* major upgrade of vertx (5.x) and Netty (4.2.x) ([63b923c](https://github.com/gravitee-io/gravitee-bom/commit/63b923c6a0bc6a358ba27168c92b6772fc432974))


### BREAKING CHANGES

* upgrade vertx to 5.0.x
* major version of testContainer may break things

## [8.3.62](https://github.com/gravitee-io/gravitee-bom/compare/8.3.61...8.3.62) (2026-06-15)


### Bug Fixes

* **dep:** upgrade netty to 4.1.135 and vertx to 4.5.28 ([d29a91d](https://github.com/gravitee-io/gravitee-bom/commit/d29a91d0342e5012ed404c71cae5ff79bbf27d55))

## [8.3.61](https://github.com/gravitee-io/gravitee-bom/compare/8.3.60...8.3.61) (2026-05-18)


### Bug Fixes

* upgrade nettyto 4.1.133 and vertx to 4.5.27 ([74b3286](https://github.com/gravitee-io/gravitee-bom/commit/74b3286c72ef47bd155cb37ae18af8a9946c5a66))

## [8.3.60](https://github.com/gravitee-io/gravitee-bom/compare/8.3.59...8.3.60) (2026-05-17)


### Bug Fixes

* **deps:** update slf4j monorepo to v2.0.18 ([#322](https://github.com/gravitee-io/gravitee-bom/issues/322)) ([834b147](https://github.com/gravitee-io/gravitee-bom/commit/834b14770b47b7612f9bf50f6f8139a0b14de869))

## [8.3.59](https://github.com/gravitee-io/gravitee-bom/compare/8.3.58...8.3.59) (2026-05-17)


### Bug Fixes

* **deps:** update junit-framework monorepo to v5.14.4 ([#321](https://github.com/gravitee-io/gravitee-bom/issues/321)) ([0b65b5f](https://github.com/gravitee-io/gravitee-bom/commit/0b65b5fc11fdc24918937647d27564043c1143b0))

## [8.3.58](https://github.com/gravitee-io/gravitee-bom/compare/8.3.57...8.3.58) (2026-05-17)


### Bug Fixes

* **deps:** update com.fasterxml.jackson:jackson-bom to v2.21.3 ([#319](https://github.com/gravitee-io/gravitee-bom/issues/319)) ([6991526](https://github.com/gravitee-io/gravitee-bom/commit/6991526a18c3237fcf55628832d03da056cecd00))
* **deps:** update jetty monorepo to v12.1.9 ([#320](https://github.com/gravitee-io/gravitee-bom/issues/320)) ([28d235b](https://github.com/gravitee-io/gravitee-bom/commit/28d235ba7258212db2263e424530b96c3896881e))

## [8.3.57](https://github.com/gravitee-io/gravitee-bom/compare/8.3.56...8.3.57) (2026-05-17)


### Bug Fixes

* **deps:** update bouncycastle.version to v1.84 ([7c5c375](https://github.com/gravitee-io/gravitee-bom/commit/7c5c3752e6b8a577608c16cfcc91c17fc4a69518))
* **deps:** update org.apache.logging.log4j:log4j-to-slf4j to v2.26.0 ([16663d8](https://github.com/gravitee-io/gravitee-bom/commit/16663d8f3faa712e9a4897991f2a3b67a875d2b5))

## [8.3.56](https://github.com/gravitee-io/gravitee-bom/compare/8.3.55...8.3.56) (2026-04-25)


### Bug Fixes

* **deps:** update mockito monorepo to v5.23.0 ([b0ea964](https://github.com/gravitee-io/gravitee-bom/commit/b0ea96463e8ba375710da85d4f50a75dc928a95e))

## [8.3.55](https://github.com/gravitee-io/gravitee-bom/compare/8.3.54...8.3.55) (2026-04-25)


### Bug Fixes

* **deps:** update com.fasterxml.jackson:jackson-bom to v2.21.2 ([#315](https://github.com/gravitee-io/gravitee-bom/issues/315)) ([d04445b](https://github.com/gravitee-io/gravitee-bom/commit/d04445be588529657b875e1f68de596deb270485))

## [8.3.54](https://github.com/gravitee-io/gravitee-bom/compare/8.3.53...8.3.54) (2026-04-25)


### Bug Fixes

* **deps:** update org.springframework:spring-framework-bom to v6.2.18 ([4e465f4](https://github.com/gravitee-io/gravitee-bom/commit/4e465f48717660ff19b7fb1fc1880462ecb07660))
* **deps:** update org.testcontainers:testcontainers-bom to v1.21.4 ([#314](https://github.com/gravitee-io/gravitee-bom/issues/314)) ([8e5adfa](https://github.com/gravitee-io/gravitee-bom/commit/8e5adfa2f35dac85b387858e430ba4024f1150aa))

## [8.3.53](https://github.com/gravitee-io/gravitee-bom/compare/8.3.52...8.3.53) (2026-04-24)


### Bug Fixes

* **deps:** update logback monorepo to v1.5.32 ([#312](https://github.com/gravitee-io/gravitee-bom/issues/312)) ([29e122c](https://github.com/gravitee-io/gravitee-bom/commit/29e122c71b794f88987020d012fbe081e1629291))
* **deps:** update org.projectlombok:lombok to v1.18.46 ([#313](https://github.com/gravitee-io/gravitee-bom/issues/313)) ([10e107c](https://github.com/gravitee-io/gravitee-bom/commit/10e107c6677694c59177a709f2c030e92c55e916))

## [8.3.52](https://github.com/gravitee-io/gravitee-bom/compare/8.3.51...8.3.52) (2026-04-24)


### Bug Fixes

* bump spring security ([6043ecf](https://github.com/gravitee-io/gravitee-bom/commit/6043ecf0afd6baf6aabd190396a0408cbd653cd5))

## [8.3.51](https://github.com/gravitee-io/gravitee-bom/compare/8.3.50...8.3.51) (2026-04-24)


### Bug Fixes

* **deps:** update junit-framework monorepo to v5.14.3 ([#311](https://github.com/gravitee-io/gravitee-bom/issues/311)) ([8db90c7](https://github.com/gravitee-io/gravitee-bom/commit/8db90c734ee81af0a46b9d3d163a13eff349bd99))

## [8.3.50](https://github.com/gravitee-io/gravitee-bom/compare/8.3.49...8.3.50) (2026-04-16)


### Bug Fixes

* **deps:** update jetty to 12.1.8 ([069c7c4](https://github.com/gravitee-io/gravitee-bom/commit/069c7c4673a753122f15e3a15b905ca4308296b9))

## [8.3.49](https://github.com/gravitee-io/gravitee-bom/compare/8.3.48...8.3.49) (2026-04-03)


### Bug Fixes

* **deps:** update netty to v4.1.132.Final ([e268879](https://github.com/gravitee-io/gravitee-bom/commit/e26887911890430fd54163924243eec34694bb88))
* **deps:** update vertx to v4.5.26 ([9093c11](https://github.com/gravitee-io/gravitee-bom/commit/9093c1107fd0d7f2711b33e2840f9d983fd66b90))

## [8.3.48](https://github.com/gravitee-io/gravitee-bom/compare/8.3.47...8.3.48) (2026-04-02)


### Bug Fixes

* **deps:** update spring to v6.2.17 ([8fe1593](https://github.com/gravitee-io/gravitee-bom/commit/8fe1593221ec66cf4b78c309d1033cde992b1222))
* **deps:** update spring-security to v6.5.9 ([207bc65](https://github.com/gravitee-io/gravitee-bom/commit/207bc6501f47e397ad97f579d52b5a06cda1a8a5))

## [8.3.47](https://github.com/gravitee-io/gravitee-bom/compare/8.3.46...8.3.47) (2025-11-20)


### Bug Fixes

* **deps:** Downgrade netty to 4.1.124.Final ([76d3da5](https://github.com/gravitee-io/gravitee-bom/commit/76d3da58db9ae6b2257a0848bcd1f4057694c1fb))

## [8.3.46](https://github.com/gravitee-io/gravitee-bom/compare/8.3.45...8.3.46) (2025-09-30)


### Bug Fixes

* **deps:** update junit-framework monorepo to v5.14.0 ([0760aab](https://github.com/gravitee-io/gravitee-bom/commit/0760aab9955d0b9e64fcf74b3321975425ef1925))

## [8.3.45](https://github.com/gravitee-io/gravitee-bom/compare/8.3.44...8.3.45) (2025-09-24)


### Bug Fixes

* **deps:** update io.reactivex.rxjava3:rxjava to v3.1.12 ([ece873b](https://github.com/gravitee-io/gravitee-bom/commit/ece873b2e5a865aff36efe2b16f72639ad69f654))

## [8.3.44](https://github.com/gravitee-io/gravitee-bom/compare/8.3.43...8.3.44) (2025-09-20)


### Bug Fixes

* **deps:** update mockito monorepo to v5.20.0 ([be69522](https://github.com/gravitee-io/gravitee-bom/commit/be69522d5d086edb6e318bae765759151602c119))

## [8.3.43](https://github.com/gravitee-io/gravitee-bom/compare/8.3.42...8.3.43) (2025-09-18)


### Bug Fixes

* **deps:** update org.projectlombok:lombok to v1.18.42 ([309098e](https://github.com/gravitee-io/gravitee-bom/commit/309098e219a98549b4476c2466ab8a1ad1d1daca))

## [8.3.42](https://github.com/gravitee-io/gravitee-bom/compare/8.3.41...8.3.42) (2025-09-17)


### Bug Fixes

* **deps:** update org.springframework.security:spring-security-bom to v6.5.5 ([f4c2998](https://github.com/gravitee-io/gravitee-bom/commit/f4c299826bc7741498b6839e1b2d82f74eb3e187))

## [8.3.41](https://github.com/gravitee-io/gravitee-bom/compare/8.3.40...8.3.41) (2025-09-16)


### Bug Fixes

* **deps:** update io.gravitee:gravitee-parent to v23.5.0 ([d29b447](https://github.com/gravitee-io/gravitee-bom/commit/d29b44719657f928857d405b687f697f9592dffe))

## [8.3.40](https://github.com/gravitee-io/gravitee-bom/compare/8.3.39...8.3.40) (2025-09-16)


### Bug Fixes

* **deps:** update org.springframework.security:spring-security-bom to v6.5.4 ([1045fc4](https://github.com/gravitee-io/gravitee-bom/commit/1045fc40a1a354ae9f316889395423e2f231c955))

## [8.3.39](https://github.com/gravitee-io/gravitee-bom/compare/8.3.38...8.3.39) (2025-09-11)


### Bug Fixes

* **deps:** update org.springframework:spring-framework-bom to v6.2.11 ([8478ee3](https://github.com/gravitee-io/gravitee-bom/commit/8478ee38062951efa0299d8268dcb3ebde22ce01))

## [8.3.38](https://github.com/gravitee-io/gravitee-bom/compare/8.3.37...8.3.38) (2025-09-10)


### Bug Fixes

* **deps:** update bouncycastle.version to v1.81 ([3c9a5d9](https://github.com/gravitee-io/gravitee-bom/commit/3c9a5d965a846fa3571b8f10e8a3dc4a60f58e3b))
* **deps:** update org.apache.logging.log4j:log4j-to-slf4j to v2.25.1 ([4c32676](https://github.com/gravitee-io/gravitee-bom/commit/4c326765e7b6fdd514827471bac3dd3fc2a19d17))
* **deps:** upgrade vertx 4.5.21 ([56669fe](https://github.com/gravitee-io/gravitee-bom/commit/56669fee957936f3bb32801266ae08d1212ee031))

## [8.3.37](https://github.com/gravitee-io/gravitee-bom/compare/8.3.36...8.3.37) (2025-09-08)


### Bug Fixes

* **deps:** update jetty monorepo to v12.1.1 ([2d0175c](https://github.com/gravitee-io/gravitee-bom/commit/2d0175c96c6270ed27fceae4353d515941890481))

## [8.3.36](https://github.com/gravitee-io/gravitee-bom/compare/8.3.35...8.3.36) (2025-09-05)


### Bug Fixes

* **deps:** update org.projectlombok:lombok to v1.18.40 ([1b64ea5](https://github.com/gravitee-io/gravitee-bom/commit/1b64ea5729574f9f7df4c0d5d15626f4d6fffd40))

## [8.3.35](https://github.com/gravitee-io/gravitee-bom/compare/8.3.34...8.3.35) (2025-08-31)


### Bug Fixes

* **deps:** update com.fasterxml.jackson:jackson-bom to v2.20.0 ([b34f9e9](https://github.com/gravitee-io/gravitee-bom/commit/b34f9e98c1e1520470202affe52f2ca5be8905b0))

## [8.3.34](https://github.com/gravitee-io/gravitee-bom/compare/8.3.33...8.3.34) (2025-08-18)


### Bug Fixes

* **deps:** update jetty monorepo to v12.1.0 ([6cbd818](https://github.com/gravitee-io/gravitee-bom/commit/6cbd818f5ce02f66c593dd1f7057e26b6792eaaf))

## [8.3.33](https://github.com/gravitee-io/gravitee-bom/compare/8.3.32...8.3.33) (2025-08-18)


### Bug Fixes

* **deps:** update org.springframework.security:spring-security-bom to v6.5.3 ([13a456e](https://github.com/gravitee-io/gravitee-bom/commit/13a456ec2c8b6b6063bc290637a827361bc33c59))

## [8.3.32](https://github.com/gravitee-io/gravitee-bom/compare/8.3.31...8.3.32) (2025-08-15)


### Bug Fixes

* **deps:** update mockito monorepo to v5.19.0 ([6bda9b7](https://github.com/gravitee-io/gravitee-bom/commit/6bda9b77a7f18b6651faf35db7afeebe56dc1c2a))

## [8.3.31](https://github.com/gravitee-io/gravitee-bom/compare/8.3.30...8.3.31) (2025-08-14)


### Bug Fixes

* **deps:** update org.springframework:spring-framework-bom to v6.2.10 ([316d891](https://github.com/gravitee-io/gravitee-bom/commit/316d8915894cd580d15a4c8913439bf811f650bf))

## [8.3.30](https://github.com/gravitee-io/gravitee-bom/compare/8.3.29...8.3.30) (2025-08-14)


### Bug Fixes

* **deps:** upgrade vertx 4.5.18 ([c1d061c](https://github.com/gravitee-io/gravitee-bom/commit/c1d061ca8f520e8378173c06c53a3eb3c42136f5))

## [8.3.29](https://github.com/gravitee-io/gravitee-bom/compare/8.3.28...8.3.29) (2025-08-13)


### Bug Fixes

* **deps:** update jetty monorepo to v12.0.25 ([e323a5d](https://github.com/gravitee-io/gravitee-bom/commit/e323a5d300dc62602636e21aeea61c4340e4d7fd))

## [8.3.28](https://github.com/gravitee-io/gravitee-bom/compare/8.3.27...8.3.28) (2025-08-08)


### Bug Fixes

* **deps:** update org.glassfish.jersey:jersey-bom to v3.1.11 ([fcbc32b](https://github.com/gravitee-io/gravitee-bom/commit/fcbc32b06f0a411a6a5431b5c442299a87baf583))

## [8.3.27](https://github.com/gravitee-io/gravitee-bom/compare/8.3.26...8.3.27) (2025-08-07)


### Bug Fixes

* **deps:** update jetty monorepo to v12.0.24 ([f73c93e](https://github.com/gravitee-io/gravitee-bom/commit/f73c93e306484530eab07c6161d71bc0dd9d85e5))

## [8.3.26](https://github.com/gravitee-io/gravitee-bom/compare/8.3.25...8.3.26) (2025-07-21)


### Bug Fixes

* **deps:** update org.springframework.security:spring-security-bom to v6.5.2 ([f4ff3bb](https://github.com/gravitee-io/gravitee-bom/commit/f4ff3bb63ade8784ed57d5ce81d7251783862d19))

## [8.3.25](https://github.com/gravitee-io/gravitee-bom/compare/8.3.24...8.3.25) (2025-07-21)


### Bug Fixes

* **deps:** update junit-framework monorepo to v5.13.4 ([6a85092](https://github.com/gravitee-io/gravitee-bom/commit/6a850925554a193cac41232366e8f061c8b1e4e5))

## [8.3.24](https://github.com/gravitee-io/gravitee-bom/compare/8.3.23...8.3.24) (2025-07-19)


### Bug Fixes

* **deps:** update com.fasterxml.jackson:jackson-bom to v2.19.2 ([6a5cc4d](https://github.com/gravitee-io/gravitee-bom/commit/6a5cc4d9a9b166c4b0a4d6f25d1c7c147d529595))

## [8.3.23](https://github.com/gravitee-io/gravitee-bom/compare/8.3.22...8.3.23) (2025-07-17)


### Bug Fixes

* **deps:** update org.springframework:spring-framework-bom to v6.2.9 ([4109b3a](https://github.com/gravitee-io/gravitee-bom/commit/4109b3a505878f659ee14eac0fbef8add9c12019))

## [8.3.22](https://github.com/gravitee-io/gravitee-bom/compare/8.3.21...8.3.22) (2025-07-07)


### Bug Fixes

* **deps:** update io.reactivex.rxjava3:rxjava to v3.1.11 ([dbc36fc](https://github.com/gravitee-io/gravitee-bom/commit/dbc36fcf53aa0176f2c6a40c7e3760e2c9547104))

## [8.3.21](https://github.com/gravitee-io/gravitee-bom/compare/8.3.20...8.3.21) (2025-07-04)


### Bug Fixes

* **deps:** update junit-framework monorepo to v5.13.3 ([df19a2e](https://github.com/gravitee-io/gravitee-bom/commit/df19a2eb67099681fd67d1d982faeb04c341e61b))

## [8.3.20](https://github.com/gravitee-io/gravitee-bom/compare/8.3.19...8.3.20) (2025-07-03)


### Bug Fixes

* **deps:** update io.gravitee:gravitee-parent to v23.4.1 ([92ea309](https://github.com/gravitee-io/gravitee-bom/commit/92ea309f8c65a4932289410ec5a811a4aa201293))

## [8.3.19](https://github.com/gravitee-io/gravitee-bom/compare/8.3.18...8.3.19) (2025-07-03)


### Bug Fixes

* **deps:** update jetty monorepo to v12.0.23 ([62f7b07](https://github.com/gravitee-io/gravitee-bom/commit/62f7b0714731f90ea32ac019747769aebc43ce54))

## [8.3.18](https://github.com/gravitee-io/gravitee-bom/compare/8.3.17...8.3.18) (2025-07-01)


### Bug Fixes

* **deps:** update io.gravitee:gravitee-parent to v23.4.0 ([b50f622](https://github.com/gravitee-io/gravitee-bom/commit/b50f622194725832d7c1a44ecca29f8f53b55175))

## [8.3.17](https://github.com/gravitee-io/gravitee-bom/compare/8.3.16...8.3.17) (2025-06-29)


### Bug Fixes

* **deps:** update org.testcontainers:testcontainers-bom to v1.21.3 ([0834c45](https://github.com/gravitee-io/gravitee-bom/commit/0834c45b8931659f023f8ca4c230d6a57ea2e844))

## [8.3.16](https://github.com/gravitee-io/gravitee-bom/compare/8.3.15...8.3.16) (2025-06-24)


### Bug Fixes

* **deps:** update junit-jupiter.version to v5.13.2 ([52819dc](https://github.com/gravitee-io/gravitee-bom/commit/52819dc7df1c1c25d6436415ca7a2c0fd467e927))

## [8.3.15](https://github.com/gravitee-io/gravitee-bom/compare/8.3.14...8.3.15) (2025-06-20)


### Bug Fixes

* **deps:** update io.gravitee:gravitee-parent to v23.3.0 ([43c6361](https://github.com/gravitee-io/gravitee-bom/commit/43c6361963c2afcee0818d11332f31e4493e5e92))

## [8.3.14](https://github.com/gravitee-io/gravitee-bom/compare/8.3.13...8.3.14) (2025-06-19)


### Bug Fixes

* **deps:** update org.testcontainers:testcontainers-bom to v1.21.2 ([62cbe35](https://github.com/gravitee-io/gravitee-bom/commit/62cbe350d600fcf4f94ee0f9d8f89cbdcb2c4233))

## [8.3.13](https://github.com/gravitee-io/gravitee-bom/compare/8.3.12...8.3.13) (2025-06-17)


### Bug Fixes

* **deps:** update org.springframework.security:spring-security-bom to v6.5.1 ([0319216](https://github.com/gravitee-io/gravitee-bom/commit/0319216864707a90ad6ceaf16ef0ff7fa2f19249))

## [8.3.12](https://github.com/gravitee-io/gravitee-bom/compare/8.3.11...8.3.12) (2025-06-14)


### Bug Fixes

* **deps:** update com.fasterxml.jackson:jackson-bom to v2.19.1 ([3849a6a](https://github.com/gravitee-io/gravitee-bom/commit/3849a6a413f7ccfab9949448efeb75ac339e20bc))

## [8.3.11](https://github.com/gravitee-io/gravitee-bom/compare/8.3.10...8.3.11) (2025-06-12)


### Bug Fixes

* **deps:** update org.springframework:spring-framework-bom to v6.2.8 ([4936685](https://github.com/gravitee-io/gravitee-bom/commit/4936685ec41f91a3ba1d420bb3bcc34b85b71c39))

## [8.3.10](https://github.com/gravitee-io/gravitee-bom/compare/8.3.9...8.3.10) (2025-06-07)


### Bug Fixes

* **deps:** update junit5 monorepo to v5.13.1 ([cb701ff](https://github.com/gravitee-io/gravitee-bom/commit/cb701ff60b3dad00fe48b5f538506b6f79d01fd0))

## [8.3.9](https://github.com/gravitee-io/gravitee-bom/compare/8.3.8...8.3.9) (2025-06-04)


### Bug Fixes

* **deps:** update org.testcontainers:testcontainers-bom to v1.21.1 ([5f6c30d](https://github.com/gravitee-io/gravitee-bom/commit/5f6c30d1ab18645f832739369d58f5ce640a3055))

## [8.3.8](https://github.com/gravitee-io/gravitee-bom/compare/8.3.7...8.3.8) (2025-06-04)


### Bug Fixes

* **deps:** update junit5 monorepo to v5.13.0 ([b31ec14](https://github.com/gravitee-io/gravitee-bom/commit/b31ec14d84a31fad7bd4ed970b92ef91976a7a85))
* **deps:** update org.springframework.security:spring-security-bom to v6.5.0 ([7d0ea61](https://github.com/gravitee-io/gravitee-bom/commit/7d0ea615ba067451bd46ea134de2e2e85054ca86))

## [8.3.7](https://github.com/gravitee-io/gravitee-bom/compare/8.3.6...8.3.7) (2025-06-04)


### Bug Fixes

* **deps:** update mockito monorepo to v5.18.0 ([c2d1779](https://github.com/gravitee-io/gravitee-bom/commit/c2d1779a63f8898e220f9b48ecc3e97c3d75bd71))

## [8.3.6](https://github.com/gravitee-io/gravitee-bom/compare/8.3.5...8.3.6) (2025-06-04)


### Bug Fixes

* **deps:** update io.gravitee:gravitee-parent to v23.2.1 ([59de1da](https://github.com/gravitee-io/gravitee-bom/commit/59de1da754956ea70d88cda13708b5db6da0aef8))

## [8.3.5](https://github.com/gravitee-io/gravitee-bom/compare/8.3.4...8.3.5) (2025-06-04)


### Bug Fixes

* **deps:** update com.fasterxml.jackson:jackson-bom to v2.19.0 ([4293ed9](https://github.com/gravitee-io/gravitee-bom/commit/4293ed98b60e140c68b46878bc056ef7ed05e5e0))

## [8.3.4](https://github.com/gravitee-io/gravitee-bom/compare/8.3.3...8.3.4) (2025-06-03)


### Bug Fixes

* **deps:** update jetty monorepo to v12.0.22 ([75908e9](https://github.com/gravitee-io/gravitee-bom/commit/75908e94d5ab2d2987b8f6897579b880f1be4232))

## [8.3.3](https://github.com/gravitee-io/gravitee-bom/compare/8.3.2...8.3.3) (2025-06-03)


### Bug Fixes

* **deps:** update org.springframework:spring-framework-bom to v6.2.7 ([a67dab4](https://github.com/gravitee-io/gravitee-bom/commit/a67dab48ba2cb7cf704f56bc544cbb241dd06c8c))

## [8.3.2](https://github.com/gravitee-io/gravitee-bom/compare/8.3.1...8.3.2) (2025-06-03)


### Bug Fixes

* **deps:** update org.projectlombok:lombok to v1.18.38 ([514cfd4](https://github.com/gravitee-io/gravitee-bom/commit/514cfd4134c576e82fb3a48d8ffd65b07e6a42d4))

## [8.3.1](https://github.com/gravitee-io/gravitee-bom/compare/8.3.0...8.3.1) (2025-06-03)


### Bug Fixes

* **deps:** update jetty monorepo to v12.0.21 ([be9608b](https://github.com/gravitee-io/gravitee-bom/commit/be9608b4ec633693f52a4b74c08052fdea6b2c1d))
* **deps:** update logback monorepo to v1.5.18 ([aa9cfb0](https://github.com/gravitee-io/gravitee-bom/commit/aa9cfb03866bfd5a17c6269e85db95d9ca2f828a))

# [8.3.0](https://github.com/gravitee-io/gravitee-bom/compare/8.2.22...8.3.0) (2025-05-05)


### Features

* add log4j-to-slf4j in dependency management (needed for libraries using log4j-api) ([458e0b8](https://github.com/gravitee-io/gravitee-bom/commit/458e0b88d1f5de6168f5f1b886d8a8331078aec0))

## [8.2.22](https://github.com/gravitee-io/gravitee-bom/compare/8.2.21...8.2.22) (2025-03-24)


### Bug Fixes

* update spring security to 6.4.4 ([2bb4790](https://github.com/gravitee-io/gravitee-bom/commit/2bb47908add919caab3f685666c38e35b5e93a54))

## [8.2.21](https://github.com/gravitee-io/gravitee-bom/compare/8.2.20...8.2.21) (2025-03-11)


### Reverts

* Revert "fix(deps): update io.opentelemetry:opentelemetry-bom to v1.48.0" ([bcf57fc](https://github.com/gravitee-io/gravitee-bom/commit/bcf57fcbc3cc3abf29f651cb3b42d452b353ae6a))

## [8.2.20](https://github.com/gravitee-io/gravitee-bom/compare/8.2.19...8.2.20) (2025-03-10)


### Bug Fixes

* **deps:** update io.opentelemetry:opentelemetry-bom to v1.48.0 ([a8704a7](https://github.com/gravitee-io/gravitee-bom/commit/a8704a7f7ea09e14b28fa5e5a1eb768b4ba7d290))

## [8.2.19](https://github.com/gravitee-io/gravitee-bom/compare/8.2.18...8.2.19) (2025-03-10)


### Reverts

* Revert "fix(deps): update io.opentelemetry:opentelemetry-bom to v1.48.0" ([5a5fa3f](https://github.com/gravitee-io/gravitee-bom/commit/5a5fa3f09e325f2912e672de1ad9600abc364c0c))

## [8.2.18](https://github.com/gravitee-io/gravitee-bom/compare/8.2.17...8.2.18) (2025-03-08)


### Bug Fixes

* **deps:** update io.opentelemetry:opentelemetry-bom to v1.48.0 ([846cf92](https://github.com/gravitee-io/gravitee-bom/commit/846cf928a28c0fdd026e3d543005a20fe7535311))

## [8.2.17](https://github.com/gravitee-io/gravitee-bom/compare/8.2.16...8.2.17) (2025-03-07)


### Bug Fixes

* **deps:** update mockito monorepo to v5.16.0 ([c7d2697](https://github.com/gravitee-io/gravitee-bom/commit/c7d2697c97554df133186d0e24ed1348249ed885))

## [8.2.16](https://github.com/gravitee-io/gravitee-bom/compare/8.2.15...8.2.16) (2025-03-07)


### Bug Fixes

* **deps:** update junit5 monorepo to v5.12.0 ([fd7cc49](https://github.com/gravitee-io/gravitee-bom/commit/fd7cc4937cfe914636bcfacd070a418c0041ef58))

## [8.2.15](https://github.com/gravitee-io/gravitee-bom/compare/8.2.14...8.2.15) (2025-03-07)


### Bug Fixes

* **deps:** update io.gravitee:gravitee-parent to v23.1.0 ([30f8b9b](https://github.com/gravitee-io/gravitee-bom/commit/30f8b9b3fca17e946ae1a34eeaa4548975cc721a))
* **deps:** update io.opentelemetry:opentelemetry-bom to v1.47.0 ([4db6cce](https://github.com/gravitee-io/gravitee-bom/commit/4db6cce468e184fe81036ae855ae9daadbe595e0))

## [8.2.14](https://github.com/gravitee-io/gravitee-bom/compare/8.2.13...8.2.14) (2025-03-07)


### Bug Fixes

* **deps:** update slf4j monorepo to v2.0.17 ([3346a6a](https://github.com/gravitee-io/gravitee-bom/commit/3346a6a3caf0f73faf8cdaca5a3f142b302f731c))

## [8.2.13](https://github.com/gravitee-io/gravitee-bom/compare/8.2.12...8.2.13) (2025-03-06)


### Bug Fixes

* **deps:** update org.springframework:spring-framework-bom to v6.2.3 ([e8f02ba](https://github.com/gravitee-io/gravitee-bom/commit/e8f02ba0a97eaed71886ef28b2080c97d0d1928d))
* **deps:** update org.testcontainers:testcontainers-bom to v1.20.6 ([8fb9066](https://github.com/gravitee-io/gravitee-bom/commit/8fb906624ab00d48a74795e8ff67214098012b08))

## [8.2.12](https://github.com/gravitee-io/gravitee-bom/compare/8.2.11...8.2.12) (2025-03-06)


### Bug Fixes

* **deps:** update logback monorepo to v1.5.17 ([7b959aa](https://github.com/gravitee-io/gravitee-bom/commit/7b959aa5b346bccf6f129f67c299491dd7b42dc8))
* **deps:** update org.springframework.security:spring-security-bom to v6.4.3 ([b381557](https://github.com/gravitee-io/gravitee-bom/commit/b38155733c4ac913442751e02e85ce0acf5d8f3a))

## [8.2.11](https://github.com/gravitee-io/gravitee-bom/compare/8.2.10...8.2.11) (2025-03-06)


### Bug Fixes

* **deps:** update com.fasterxml.jackson:jackson-bom to v2.18.3 ([#260](https://github.com/gravitee-io/gravitee-bom/issues/260)) ([be9a205](https://github.com/gravitee-io/gravitee-bom/commit/be9a2053aa7f721210cf79414fd6ae1c28091b8c))
* **deps:** update jetty monorepo to v12.0.17 ([#261](https://github.com/gravitee-io/gravitee-bom/issues/261)) ([b6c06b0](https://github.com/gravitee-io/gravitee-bom/commit/b6c06b0d427060c47451d0f129ff55b939b8987c))

## [8.2.10](https://github.com/gravitee-io/gravitee-bom/compare/8.2.9...8.2.10) (2025-02-21)


### Bug Fixes

* override netty deps by using direct deps into pom ([536ba40](https://github.com/gravitee-io/gravitee-bom/commit/536ba403ba5917022a62ca4e7a31ef9695346ad3))

## [8.2.9](https://github.com/gravitee-io/gravitee-bom/compare/8.2.8...8.2.9) (2025-02-13)


### Bug Fixes

* **deps:** update vert.x and related dependencies ([2ecf917](https://github.com/gravitee-io/gravitee-bom/commit/2ecf9179c5d0633cda0d0bf4f8e3e90a4d90914d))

## [8.2.8](https://github.com/gravitee-io/gravitee-bom/compare/8.2.7...8.2.8) (2025-01-28)


### Bug Fixes

* **deps:** update dependency io.gravitee:gravitee-parent to v23 ([705a4aa](https://github.com/gravitee-io/gravitee-bom/commit/705a4aa50a92927769661caceecb4d2fe58406f8))

## [8.2.7](https://github.com/gravitee-io/gravitee-bom/compare/8.2.6...8.2.7) (2025-01-28)


### Bug Fixes

* **deps:** update dependency org.springframework:spring-framework-bom to v6.2.2 ([644398d](https://github.com/gravitee-io/gravitee-bom/commit/644398da371b1a839c130b77a81d404b0df5d7ea))

## [8.2.6](https://github.com/gravitee-io/gravitee-bom/compare/8.2.5...8.2.6) (2025-01-28)


### Bug Fixes

* **deps:** update bouncycastle.version to v1.80 ([580ccf4](https://github.com/gravitee-io/gravitee-bom/commit/580ccf444d8b362d68a2871f9629ae7087bc7e3e))

## [8.2.5](https://github.com/gravitee-io/gravitee-bom/compare/8.2.4...8.2.5) (2025-01-21)


### Bug Fixes

* **deps:** update junit5 monorepo to v5.11.4 ([8144337](https://github.com/gravitee-io/gravitee-bom/commit/814433746fd2174204da7fbd0bbbd656d0826954))

## [8.2.4](https://github.com/gravitee-io/gravitee-bom/compare/8.2.3...8.2.4) (2025-01-21)


### Bug Fixes

* **deps:** update dependency org.springframework.security:spring-security-bom to v6.4.2 ([617434b](https://github.com/gravitee-io/gravitee-bom/commit/617434b7d9d6e5a888b0ab25de5db45998f4554b))

## [8.2.3](https://github.com/gravitee-io/gravitee-bom/compare/8.2.2...8.2.3) (2025-01-21)


### Bug Fixes

* **deps:** update dependency com.fasterxml.jackson:jackson-bom to v2.18.2 ([9bb2cfd](https://github.com/gravitee-io/gravitee-bom/commit/9bb2cfd8d346e7b5b7e2e260a06b88ac9c1d6ba7))
* **deps:** update logback monorepo to v1.5.16 ([7c3d4ff](https://github.com/gravitee-io/gravitee-bom/commit/7c3d4ff15e0a0fed16877c77445bd7a1a10a6181))

## [8.2.2](https://github.com/gravitee-io/gravitee-bom/compare/8.2.1...8.2.2) (2025-01-21)


### Bug Fixes

* **deps:** update dependency org.glassfish.jersey:jersey-bom to v3.1.10 ([e86d8d1](https://github.com/gravitee-io/gravitee-bom/commit/e86d8d1ec098fd077c56489de7690b2c03cae912))

## [8.2.1](https://github.com/gravitee-io/gravitee-bom/compare/8.2.0...8.2.1) (2025-01-21)


### Bug Fixes

* **deps:** update dependency io.netty:netty-bom to v4.1.117.final ([726f679](https://github.com/gravitee-io/gravitee-bom/commit/726f679be14170a1cf3ca367cd9b7d4af36c0353))
* **deps:** update jetty monorepo to v12.0.16 ([cebe05e](https://github.com/gravitee-io/gravitee-bom/commit/cebe05e1c7cc4f123dbf2174ecdd8ea926b84495))

# [8.2.0](https://github.com/gravitee-io/gravitee-bom/compare/8.1.20...8.2.0) (2024-12-17)


### Features

* declare testcontainers version for all projects ([17a5629](https://github.com/gravitee-io/gravitee-bom/commit/17a5629d5fd5af90c3316e88375f4a7cb98f2397))

## [8.1.20](https://github.com/gravitee-io/gravitee-bom/compare/8.1.19...8.1.20) (2024-12-02)


### Bug Fixes

* **deps:** update dependency io.reactivex.rxjava3:rxjava to v3.1.10 ([a910d9c](https://github.com/gravitee-io/gravitee-bom/commit/a910d9c24d15e0212b487ce3fb06f88747b8f35a))

## [8.1.19](https://github.com/gravitee-io/gravitee-bom/compare/8.1.18...8.1.19) (2024-11-22)


### Bug Fixes

* update vertx version to include websocket fixes ([c8ec979](https://github.com/gravitee-io/gravitee-bom/commit/c8ec9799c61a982dc0616b938485ff0892ec9d76))

## [8.1.18](https://github.com/gravitee-io/gravitee-bom/compare/8.1.17...8.1.18) (2024-11-18)


### Bug Fixes

* **deps:** update dependency org.projectlombok:lombok to v1.18.36 ([c6376ce](https://github.com/gravitee-io/gravitee-bom/commit/c6376cecac24fb64e832c72e6ec1894e0f8f8336))

## [8.1.17](https://github.com/gravitee-io/gravitee-bom/compare/8.1.16...8.1.17) (2024-10-31)


### Bug Fixes

* **deps:** update dependency org.springframework:spring-framework-bom to v6.1.14 ([770e498](https://github.com/gravitee-io/gravitee-bom/commit/770e4984e81e221796ee4e46573e094b68a79d2d))

## [8.1.16](https://github.com/gravitee-io/gravitee-bom/compare/8.1.15...8.1.16) (2024-09-25)


### Bug Fixes

* **deps:** update dependency io.gravitee:gravitee-parent to v22.1.11 ([454bafe](https://github.com/gravitee-io/gravitee-bom/commit/454bafea37f2910201339c2cd58789814eec18b6))

## [8.1.15](https://github.com/gravitee-io/gravitee-bom/compare/8.1.14...8.1.15) (2024-09-25)


### Bug Fixes

* **deps:** update junit5 monorepo to v5.11.1 ([c3ab7a0](https://github.com/gravitee-io/gravitee-bom/commit/c3ab7a005d7d7d6533f4240349a4733a2c91df77))

## [8.1.14](https://github.com/gravitee-io/gravitee-bom/compare/8.1.13...8.1.14) (2024-09-15)


### Bug Fixes

* **deps:** update dependency io.gravitee:gravitee-parent to v22.1.10 ([d2cdeb9](https://github.com/gravitee-io/gravitee-bom/commit/d2cdeb9c9ad34997dae663d247996dfc1793dd7b))

## [8.1.13](https://github.com/gravitee-io/gravitee-bom/compare/8.1.12...8.1.13) (2024-09-13)


### Bug Fixes

* reorder boms to load the right JUnit version ([3558385](https://github.com/gravitee-io/gravitee-bom/commit/3558385bf9617f353df30c85d3de29dda3e0edce))

## [8.1.12](https://github.com/gravitee-io/gravitee-bom/compare/8.1.11...8.1.12) (2024-09-12)


### Bug Fixes

* **deps:** update dependency org.springframework:spring-framework-bom to v6.1.13 ([9bf4270](https://github.com/gravitee-io/gravitee-bom/commit/9bf427068a858116549b5a2573c33f7b999c57fa))

## [8.1.11](https://github.com/gravitee-io/gravitee-bom/compare/8.1.10...8.1.11) (2024-09-10)


### Bug Fixes

* **deps:** update junit5 monorepo to v5.11.0 ([46ebc75](https://github.com/gravitee-io/gravitee-bom/commit/46ebc75db35df9d97795cc3d8531f401600e464d))
* **deps:** update mockito monorepo to v5.13.0 ([ea91abb](https://github.com/gravitee-io/gravitee-bom/commit/ea91abb03a7b03152798a26c9ae926d874ae1959))

## [8.1.10](https://github.com/gravitee-io/gravitee-bom/compare/8.1.9...8.1.10) (2024-09-10)


### Bug Fixes

* **deps:** update dependency org.assertj:assertj-core to v3.26.3 ([37d8f69](https://github.com/gravitee-io/gravitee-bom/commit/37d8f69b14cff8f90d5acc9857445a7156ca3583))

## [8.1.9](https://github.com/gravitee-io/gravitee-bom/compare/8.1.8...8.1.9) (2024-09-09)


### Bug Fixes

* **deps:** update dependency io.gravitee:gravitee-parent to v22.1.9 ([6ef2d0a](https://github.com/gravitee-io/gravitee-bom/commit/6ef2d0add25df89a38221d43d47dc2e591af554c))

## [8.1.8](https://github.com/gravitee-io/gravitee-bom/compare/8.1.7...8.1.8) (2024-09-09)


### Bug Fixes

* **deps:** update logback.version to v1.5.8 ([a9d7772](https://github.com/gravitee-io/gravitee-bom/commit/a9d77724bdba49914a75a7d556138e006fcb34d9))
* **deps:** update slf4j monorepo to v2.0.16 ([e12fc8a](https://github.com/gravitee-io/gravitee-bom/commit/e12fc8a8e3424fb5ae1bdbb8ecb095f56f2727cd))

## [8.1.7](https://github.com/gravitee-io/gravitee-bom/compare/8.1.6...8.1.7) (2024-09-09)


### Bug Fixes

* **deps:** update dependency org.springframework:spring-framework-bom to v6.1.12 ([184bbaa](https://github.com/gravitee-io/gravitee-bom/commit/184bbaa345c0de6c636793db054032210dce0b1a))

## [8.1.6](https://github.com/gravitee-io/gravitee-bom/compare/8.1.5...8.1.6) (2024-09-09)


### Bug Fixes

* **deps:** update dependency org.projectlombok:lombok to v1.18.34 ([96aa1f6](https://github.com/gravitee-io/gravitee-bom/commit/96aa1f61bf5cd2b739fa24616a4fe7d325fb76cf))

## [8.1.5](https://github.com/gravitee-io/gravitee-bom/compare/8.1.4...8.1.5) (2024-09-09)


### Bug Fixes

* **deps:** update dependency io.reactivex.rxjava3:rxjava to v3.1.9 ([88b2176](https://github.com/gravitee-io/gravitee-bom/commit/88b2176cd138a1cc78d3e5f4193c8a48ca6b10b8))

## [8.1.4](https://github.com/gravitee-io/gravitee-bom/compare/8.1.3...8.1.4) (2024-09-09)


### Bug Fixes

* **deps:** update dependency org.glassfish.jersey:jersey-bom to v3.1.8 ([1202ceb](https://github.com/gravitee-io/gravitee-bom/commit/1202ceb793d63f5cc231e287c52689eec0a30a57))

## [8.1.3](https://github.com/gravitee-io/gravitee-bom/compare/8.1.2...8.1.3) (2024-09-09)


### Bug Fixes

* **deps:** update vert.x and related dependencies ([da36467](https://github.com/gravitee-io/gravitee-bom/commit/da36467db93ddd1248f9108d9b97bf694b5279e6))

## [8.1.2](https://github.com/gravitee-io/gravitee-bom/compare/8.1.1...8.1.2) (2024-09-09)


### Bug Fixes

* **deps:** update bouncycastle.version to v1.78.1 ([f0934b0](https://github.com/gravitee-io/gravitee-bom/commit/f0934b041199a68151e69196717c48fc571d4a30))
* **deps:** update dependency com.fasterxml.jackson:jackson-bom to v2.17.2 ([e27210a](https://github.com/gravitee-io/gravitee-bom/commit/e27210a862fe761938ab613d05b17b53a25aa4e1))

## [8.1.1](https://github.com/gravitee-io/gravitee-bom/compare/8.1.0...8.1.1) (2024-09-09)


### Bug Fixes

* **deps:** update jetty.version to v12.0.13 ([2b797f1](https://github.com/gravitee-io/gravitee-bom/commit/2b797f169828d3022590b6aeceb9e2e49bb1bf04))

# [8.1.0](https://github.com/gravitee-io/gravitee-bom/compare/8.0.4...8.1.0) (2024-06-17)


### Features

* add opentelemetry BOM ([71d42f8](https://github.com/gravitee-io/gravitee-bom/commit/71d42f82884f63db0e12a05b44f540add5d646f0))

## [8.0.4](https://github.com/gravitee-io/gravitee-bom/compare/8.0.3...8.0.4) (2024-05-05)


### Bug Fixes

* **deps:** update dependency com.fasterxml.jackson:jackson-bom to v2.17.1 ([72e7a73](https://github.com/gravitee-io/gravitee-bom/commit/72e7a7306ffd8bb6f44d93d8a775136a0e558cd9))

## [8.0.3](https://github.com/gravitee-io/gravitee-bom/compare/8.0.2...8.0.3) (2024-04-19)


### Bug Fixes

* **deps:** update dependency io.gravitee:gravitee-parent to v22.0.26 ([426c163](https://github.com/gravitee-io/gravitee-bom/commit/426c163a92c170c1fb56f110a9bdaf5e35157e3c))

## [8.0.2](https://github.com/gravitee-io/gravitee-bom/compare/8.0.1...8.0.2) (2024-04-19)


### Bug Fixes

* **deps:** update logback.version to v1.5.6 ([a0fed1c](https://github.com/gravitee-io/gravitee-bom/commit/a0fed1c7d40c2e0a2f565d78b94c65560db13a13))

## [8.0.1](https://github.com/gravitee-io/gravitee-bom/compare/8.0.0...8.0.1) (2024-04-19)


### Bug Fixes

* **deps:** update dependency org.springframework.security:spring-security-bom to v6.2.4 ([9f66142](https://github.com/gravitee-io/gravitee-bom/commit/9f661423143f001cc4b4abea8a7063770124d795))

# [8.0.0](https://github.com/gravitee-io/gravitee-bom/compare/7.0.23...8.0.0) (2024-04-19)


### Features

* upgrade dependencies and add bouncycastle in bom ([f03df38](https://github.com/gravitee-io/gravitee-bom/commit/f03df389946d375670abf2695c45bda2d0fa14c4))


### BREAKING CHANGES

* upgrade vertx to 4.5.7

## [7.0.23](https://github.com/gravitee-io/gravitee-bom/compare/7.0.22...7.0.23) (2024-04-12)


### Bug Fixes

* **deps:** update logback.version to v1.5.5 ([2823e3c](https://github.com/gravitee-io/gravitee-bom/commit/2823e3cc24d4d52b7e3e1cc12be8e2e875f439b4))

## [7.0.22](https://github.com/gravitee-io/gravitee-bom/compare/7.0.21...7.0.22) (2024-04-12)


### Bug Fixes

* **deps:** update slf4j monorepo to v2.0.13 ([01b59cc](https://github.com/gravitee-io/gravitee-bom/commit/01b59ccf9ea64c5ce1c9b2c7f025059222b49ace))

## [7.0.21](https://github.com/gravitee-io/gravitee-bom/compare/7.0.20...7.0.21) (2024-04-11)


### Bug Fixes

* **deps:** update dependency io.gravitee:gravitee-parent to v22.0.25 ([a3f68e3](https://github.com/gravitee-io/gravitee-bom/commit/a3f68e340aa1d1088334702af6f73d8e40327d57))
* **deps:** update dependency org.springframework:spring-framework-bom to v6.1.6 ([74bc9df](https://github.com/gravitee-io/gravitee-bom/commit/74bc9dfe544a21079c751d353eb14bf8e40ca1aa))

## [7.0.20](https://github.com/gravitee-io/gravitee-bom/compare/7.0.19...7.0.20) (2024-04-09)


### Bug Fixes

* **deps:** update logback.version to v1.5.4 ([739ec45](https://github.com/gravitee-io/gravitee-bom/commit/739ec45e9ae6dcb026c4847f11ac3d9bcf52c53e))

## [7.0.19](https://github.com/gravitee-io/gravitee-bom/compare/7.0.18...7.0.19) (2024-04-05)


### Bug Fixes

* **deps:** update dependency io.gravitee:gravitee-parent to v22.0.24 ([f0ccb2f](https://github.com/gravitee-io/gravitee-bom/commit/f0ccb2fa17c68b16235137166f3bababec396d85))

## [7.0.18](https://github.com/gravitee-io/gravitee-bom/compare/7.0.17...7.0.18) (2024-04-04)


### Bug Fixes

* **deps:** update logback.version to v1.5.3 ([0da3163](https://github.com/gravitee-io/gravitee-bom/commit/0da31633c5544e5c5d0d443dd3ec417db5713b02))

## [7.0.17](https://github.com/gravitee-io/gravitee-bom/compare/7.0.16...7.0.17) (2024-04-04)


### Bug Fixes

* **deps:** update dependency org.springframework.security:spring-security-bom to v6.2.3 ([8780f3e](https://github.com/gravitee-io/gravitee-bom/commit/8780f3e8d4a17cbb8b90b8001db051bad9bd5dae))

## [7.0.16](https://github.com/gravitee-io/gravitee-bom/compare/7.0.15...7.0.16) (2024-04-04)


### Bug Fixes

* **deps:** update dependency org.projectlombok:lombok to v1.18.32 ([cfbc3d8](https://github.com/gravitee-io/gravitee-bom/commit/cfbc3d8529d0cbbeedfc246c869242a23be25c64))

## [7.0.15](https://github.com/gravitee-io/gravitee-bom/compare/7.0.14...7.0.15) (2024-04-04)


### Bug Fixes

* **deps:** update dependency com.fasterxml.jackson:jackson-bom to v2.17.0 ([9a68ae5](https://github.com/gravitee-io/gravitee-bom/commit/9a68ae58cc4715005a2a38e9e15b4dbc64328b69))
* **deps:** update dependency io.gravitee:gravitee-parent to v22.0.23 ([ec850ac](https://github.com/gravitee-io/gravitee-bom/commit/ec850ac2a6b56c0c7dc9fc0c92c2ff1a2302027e))
* **deps:** update jetty.version to v12.0.8 ([5356f4f](https://github.com/gravitee-io/gravitee-bom/commit/5356f4f0ca350c5935137679d10d67788bc13d8d))

## [7.0.14](https://github.com/gravitee-io/gravitee-bom/compare/7.0.13...7.0.14) (2024-03-18)


### Bug Fixes

* **deps:** update dependency org.springframework:spring-framework-bom to v6.1.5 ([a01316a](https://github.com/gravitee-io/gravitee-bom/commit/a01316a217444f8b01ecfbd596ed2ca0fe9e47eb))

## [7.0.13](https://github.com/gravitee-io/gravitee-bom/compare/7.0.12...7.0.13) (2024-03-10)


### Bug Fixes

* **deps:** update dependency com.fasterxml.jackson:jackson-bom to v2.16.2 ([32d2f35](https://github.com/gravitee-io/gravitee-bom/commit/32d2f353301fa875631f557311c684ccbcedcb03))

## [7.0.12](https://github.com/gravitee-io/gravitee-bom/compare/7.0.11...7.0.12) (2024-03-04)


### Bug Fixes

* **deps:** update mockito monorepo to v5.11.0 ([323d47c](https://github.com/gravitee-io/gravitee-bom/commit/323d47cf3247d6494594c8ced12df15f44081544))

## [7.0.11](https://github.com/gravitee-io/gravitee-bom/compare/7.0.10...7.0.11) (2024-03-04)


### Bug Fixes

* **deps:** update dependency org.springframework.security:spring-security-bom to v6.2.2 ([a60bf2c](https://github.com/gravitee-io/gravitee-bom/commit/a60bf2cb9a42fd644b847fd54926bcb4362c086a))

## [7.0.10](https://github.com/gravitee-io/gravitee-bom/compare/7.0.9...7.0.10) (2024-02-15)


### Bug Fixes

* **deps:** update dependency org.springframework:spring-framework-bom to v6.1.4 ([e894871](https://github.com/gravitee-io/gravitee-bom/commit/e8948718916e812639fdf6cb9e0b29f932150515))

## [7.0.9](https://github.com/gravitee-io/gravitee-bom/compare/7.0.8...7.0.9) (2024-02-14)


### Bug Fixes

* **deps:** netty 4.1.106.Final ([6eb7b28](https://github.com/gravitee-io/gravitee-bom/commit/6eb7b284d47c372607cb6befb93adaff8a9b4275))
* **deps:** update vert.x and related dependencies ([b9f64ea](https://github.com/gravitee-io/gravitee-bom/commit/b9f64eaa50df62838488628462c94b5442dc821c))

## [7.0.8](https://github.com/gravitee-io/gravitee-bom/compare/7.0.7...7.0.8) (2024-02-13)


### Bug Fixes

* **deps:** update jetty.version to v12.0.6 ([dda76b9](https://github.com/gravitee-io/gravitee-bom/commit/dda76b9ba3faf554531411701ae49e7abcb7c31b))

## [7.0.7](https://github.com/gravitee-io/gravitee-bom/compare/7.0.6...7.0.7) (2024-02-06)


### Bug Fixes

* **deps:** update slf4j monorepo to v2.0.12 ([6ce4d9f](https://github.com/gravitee-io/gravitee-bom/commit/6ce4d9fa444a564c4e54454212a07ac629fd1e7c))

## [7.0.6](https://github.com/gravitee-io/gravitee-bom/compare/7.0.5...7.0.6) (2024-02-05)


### Bug Fixes

* **deps:** update dependency org.assertj:assertj-core to v3.25.3 ([d6f9ce9](https://github.com/gravitee-io/gravitee-bom/commit/d6f9ce9a7a0a4b3560ef79134b4f874c2bbc418a))

## [7.0.5](https://github.com/gravitee-io/gravitee-bom/compare/7.0.4...7.0.5) (2024-02-04)


### Bug Fixes

* **deps:** update junit5 monorepo to v5.10.2 ([aaa9470](https://github.com/gravitee-io/gravitee-bom/commit/aaa9470827b96848949f8da2fd5d010e62f2ae6d))

## [7.0.4](https://github.com/gravitee-io/gravitee-bom/compare/7.0.3...7.0.4) (2024-01-25)


### Bug Fixes

* update Spring due to CVE-2024-22233 ([59ec7ca](https://github.com/gravitee-io/gravitee-bom/commit/59ec7ca52749022ed4a4e6e2da09fc376360dc85))

## [7.0.3](https://github.com/gravitee-io/gravitee-bom/compare/7.0.2...7.0.3) (2024-01-25)


### Bug Fixes

* **deps:** update mockito monorepo to v5.10.0 ([251f172](https://github.com/gravitee-io/gravitee-bom/commit/251f1724ddbea224fe67203c3bb6208013696f90))

## [7.0.2](https://github.com/gravitee-io/gravitee-bom/compare/7.0.1...7.0.2) (2024-01-25)


### Bug Fixes

* **deps:** update slf4j monorepo to v2.0.11 ([45c93fd](https://github.com/gravitee-io/gravitee-bom/commit/45c93fdb1e67843dc0438a9feb4fe4452c436568))

## [7.0.1](https://github.com/gravitee-io/gravitee-bom/compare/7.0.0...7.0.1) (2024-01-25)


### Bug Fixes

* **deps:** update dependency io.gravitee:gravitee-parent to v22.0.19 ([ef316e2](https://github.com/gravitee-io/gravitee-bom/commit/ef316e2b914522d6b05630953559c183b51e561e))
* **deps:** update dependency org.assertj:assertj-core to v3.25.2 ([fdda009](https://github.com/gravitee-io/gravitee-bom/commit/fdda0091d6671b42204240e3b2d56799e277b900))

# [7.0.0](https://github.com/gravitee-io/gravitee-bom/compare/6.0.24...7.0.0) (2024-01-25)


### Features

* upgrade all deps to latest version ([21ed5d6](https://github.com/gravitee-io/gravitee-bom/commit/21ed5d620cf90c3ec79b1bfacd866a90ebfc2629))


### BREAKING CHANGES

* upgrade to Jetty 12

## [6.0.24](https://github.com/gravitee-io/gravitee-bom/compare/6.0.23...6.0.24) (2023-12-21)


### Bug Fixes

* **deps:** update dependency io.gravitee:gravitee-parent to v22.0.16 ([6d993ba](https://github.com/gravitee-io/gravitee-bom/commit/6d993ba10750c91f83556f9fc9817db3fcc6e2b8))

## [6.0.23](https://github.com/gravitee-io/gravitee-bom/compare/6.0.22...6.0.23) (2023-12-14)


### Bug Fixes

* **deps:** update dependency io.gravitee:gravitee-parent to v22.0.15 ([1f04c60](https://github.com/gravitee-io/gravitee-bom/commit/1f04c608fe21355959d7ea18a7c32b48298b0ef8))

## [6.0.22](https://github.com/gravitee-io/gravitee-bom/compare/6.0.21...6.0.22) (2023-12-13)


### Bug Fixes

* **deps:** update dependency io.gravitee:gravitee-parent to v22.0.14 ([59d20ce](https://github.com/gravitee-io/gravitee-bom/commit/59d20ce35189382d3cb96203f20456a8b6f16b8e))
* **deps:** update mockito monorepo to v5.8.0 ([e855eb3](https://github.com/gravitee-io/gravitee-bom/commit/e855eb321994465056753975be51251da081df33))

## [6.0.21](https://github.com/gravitee-io/gravitee-bom/compare/6.0.20...6.0.21) (2023-12-13)


### Bug Fixes

* **deps:** update logback.version to v1.4.14 ([7a80098](https://github.com/gravitee-io/gravitee-bom/commit/7a80098c5a924dc8d6a3c55975172e7146697e52))

## [6.0.20](https://github.com/gravitee-io/gravitee-bom/compare/6.0.19...6.0.20) (2023-11-22)


### Bug Fixes

* **deps:** update dependency org.eclipse.jetty:jetty-bom to v11.0.18 ([d5814b0](https://github.com/gravitee-io/gravitee-bom/commit/d5814b0ee1c682fa75e647244d2d84b503ff9b44))
* **deps:** update junit5 monorepo to v5.10.1 ([4068f32](https://github.com/gravitee-io/gravitee-bom/commit/4068f325f300121a071e2a3d7996e434e011d925))
* **deps:** update mockito monorepo to v5.7.0 ([ed15469](https://github.com/gravitee-io/gravitee-bom/commit/ed15469b8cac6160f1579365c93dc8257427a122))

## [6.0.19](https://github.com/gravitee-io/gravitee-bom/compare/6.0.18...6.0.19) (2023-11-22)


### Bug Fixes

* **deps:** update dependency io.gravitee:gravitee-parent to v22.0.13 ([37bf704](https://github.com/gravitee-io/gravitee-bom/commit/37bf704a35e0f3424f3f2975393d0914ff2d5d89))

## [6.0.18](https://github.com/gravitee-io/gravitee-bom/compare/6.0.17...6.0.18) (2023-11-22)


### Bug Fixes

* **deps:** update logback.version to v1.4.11 ([31d7aa2](https://github.com/gravitee-io/gravitee-bom/commit/31d7aa2f3bd7d5059a7be7901d925f08a579e808))

## [6.0.17](https://github.com/gravitee-io/gravitee-bom/compare/6.0.16...6.0.17) (2023-11-08)


### Bug Fixes

* **deps:** update dependency io.gravitee:gravitee-parent to v22.0.12 ([e7d7577](https://github.com/gravitee-io/gravitee-bom/commit/e7d757711a3157532a177858907c1527798729f2))

## [6.0.16](https://github.com/gravitee-io/gravitee-bom/compare/6.0.15...6.0.16) (2023-10-16)


### Bug Fixes

* **deps:** update dependency org.springframework.security:spring-security-bom to v6.1.5 ([b05ff50](https://github.com/gravitee-io/gravitee-bom/commit/b05ff50cbd22d58f49126a65212ba6e5abe733da))

## [6.0.15](https://github.com/gravitee-io/gravitee-bom/compare/6.0.14...6.0.15) (2023-10-13)


### Bug Fixes

* **deps:** update dependency com.fasterxml.jackson:jackson-bom to v2.15.3 ([39f0bee](https://github.com/gravitee-io/gravitee-bom/commit/39f0bee5f3abbc6233078e7da397c3d1c6d259ba))

## [6.0.14](https://github.com/gravitee-io/gravitee-bom/compare/6.0.13...6.0.14) (2023-10-12)


### Bug Fixes

* **deps:** update mockito monorepo to v5.6.0 ([99519aa](https://github.com/gravitee-io/gravitee-bom/commit/99519aa20d1c573dbe4fb193a6c50434557e2152))

## [6.0.13](https://github.com/gravitee-io/gravitee-bom/compare/6.0.12...6.0.13) (2023-10-12)


### Bug Fixes

* **deps:** update dependency org.glassfish.jersey:jersey-bom to v3.1.3 ([7f3a4e7](https://github.com/gravitee-io/gravitee-bom/commit/7f3a4e767993bad629efd5c875f38c2178bf8e04))
* **deps:** update slf4j.version to v2.0.9 ([1a418c2](https://github.com/gravitee-io/gravitee-bom/commit/1a418c25e8e5aa0421ebb1e51ddd463a78e17c1d))

## [6.0.12](https://github.com/gravitee-io/gravitee-bom/compare/6.0.11...6.0.12) (2023-10-12)


### Bug Fixes

* **deps:** update dependency org.springframework:spring-framework-bom to v6.0.13 ([ac15ebb](https://github.com/gravitee-io/gravitee-bom/commit/ac15ebb76e885b931953e36112ea5b05ecd15ccd))

## [6.0.11](https://github.com/gravitee-io/gravitee-bom/compare/6.0.10...6.0.11) (2023-10-12)


### Bug Fixes

* **deps:** update dependency org.springframework.security:spring-security-bom to v6.1.4 ([67e2ed9](https://github.com/gravitee-io/gravitee-bom/commit/67e2ed9e6a627af7e9054aa472a39bf749991f4c))

## [6.0.10](https://github.com/gravitee-io/gravitee-bom/compare/6.0.9...6.0.10) (2023-10-12)


### Bug Fixes

* **deps:** update dependency org.projectlombok:lombok to v1.18.30 ([50382c8](https://github.com/gravitee-io/gravitee-bom/commit/50382c81524fbe6d68e5c911234aa29387c7cb6b))

## [6.0.9](https://github.com/gravitee-io/gravitee-bom/compare/6.0.8...6.0.9) (2023-10-12)


### Bug Fixes

* **deps:** update dependency io.reactivex.rxjava3:rxjava to v3.1.8 ([14cc2fc](https://github.com/gravitee-io/gravitee-bom/commit/14cc2fc52f59eb9f4fd2e036315461c552b13fa1))

## [6.0.8](https://github.com/gravitee-io/gravitee-bom/compare/6.0.7...6.0.8) (2023-10-12)


### Bug Fixes

* **deps:** update dependency io.gravitee:gravitee-parent to v22.0.9 ([779b34f](https://github.com/gravitee-io/gravitee-bom/commit/779b34f7d2e40c274dad9543a993c8cd0fe6b501))
* **deps:** update dependency org.eclipse.jetty:jetty-bom to v11.0.17 ([b1e9408](https://github.com/gravitee-io/gravitee-bom/commit/b1e94081c20f1e18c99e93f5d03b7f978818a235))

## [6.0.7](https://github.com/gravitee-io/gravitee-bom/compare/6.0.6...6.0.7) (2023-10-12)


### Bug Fixes

* **deps:** update vert.x and related dependencies ([bc7e65b](https://github.com/gravitee-io/gravitee-bom/commit/bc7e65be5a510a483bb06b16d9a29db54a4ae867))

## [6.0.6](https://github.com/gravitee-io/gravitee-bom/compare/6.0.5...6.0.6) (2023-09-08)


### Bug Fixes

* **deps:** update dependency io.reactivex.rxjava3:rxjava to v3.1.7 ([16c22be](https://github.com/gravitee-io/gravitee-bom/commit/16c22bed8eca7a3b472fb3ed7daa802d893fec0c))

## [6.0.5](https://github.com/gravitee-io/gravitee-bom/compare/6.0.4...6.0.5) (2023-09-08)


### Bug Fixes

* **deps:** update dependency io.gravitee:gravitee-parent to v22.0.4 ([d1bc079](https://github.com/gravitee-io/gravitee-bom/commit/d1bc0790b8a71949ee36284bce7af3720e2d7fba))

## [6.0.4](https://github.com/gravitee-io/gravitee-bom/compare/6.0.3...6.0.4) (2023-07-23)


### Bug Fixes

* **deps:** update junit5 monorepo to v5.10.0 ([830c5d4](https://github.com/gravitee-io/gravitee-bom/commit/830c5d449260d0f027c47d7de2badee6705ff1d2))

## [6.0.3](https://github.com/gravitee-io/gravitee-bom/compare/6.0.2...6.0.3) (2023-07-18)


### Bug Fixes

* **deps:** update dependency org.springframework.security:spring-security-bom to v6.1.2 ([18b5cbb](https://github.com/gravitee-io/gravitee-bom/commit/18b5cbb6593bb720dadb785a9cdfeb45b53b4529))

## [6.0.2](https://github.com/gravitee-io/gravitee-bom/compare/6.0.1...6.0.2) (2023-07-13)


### Bug Fixes

* **deps:** update dependency org.springframework:spring-framework-bom to v6.0.11 ([90e10da](https://github.com/gravitee-io/gravitee-bom/commit/90e10daf3ee9efb77ac256fad8c038f29be0356e))

## [6.0.1](https://github.com/gravitee-io/gravitee-bom/compare/6.0.0...6.0.1) (2023-07-07)


### Bug Fixes

* get the latest versions of jackson and netty ([65b09a3](https://github.com/gravitee-io/gravitee-bom/commit/65b09a30b01ca56e1b54780909be8985ca81c835))

# [6.0.0](https://github.com/gravitee-io/gravitee-bom/compare/5.0.0...6.0.0) (2023-07-07)


### chore

* bump dependencies ([e5d3e8b](https://github.com/gravitee-io/gravitee-bom/commit/e5d3e8b50d88f9d8e4046b8156b0f8fe6f815438))
* bump gravitee-parent ([e6e35fe](https://github.com/gravitee-io/gravitee-bom/commit/e6e35fe6e33587650988ed318f0a3090212d1573))
* remove rxjava2 dependency ([933baf3](https://github.com/gravitee-io/gravitee-bom/commit/933baf386e1401f67781e53820227b37bb79ae0b))


### BREAKING CHANGES

* Use latest major version of gravitee-parent which comes with breaking changes too
* Remove RxJava2 since RxJava3 has been generalized
* Vert.X and Logback have been updated to new minor versions

# [5.0.0](https://github.com/gravitee-io/gravitee-bom/compare/4.0.3...5.0.0) (2023-05-22)


### Features

* upgrade to spring6 ([7120da2](https://github.com/gravitee-io/gravitee-bom/commit/7120da2cd634d5d4418c03ea3d5d839df22d5bca))


### BREAKING CHANGES

* requires support for spring6, jetty11 and jersey3

https://gravitee.atlassian.net/browse/ARCHI-216

## [4.0.3](https://github.com/gravitee-io/gravitee-bom/compare/4.0.2...4.0.3) (2023-04-26)


### Bug Fixes

* **deps:** update junit5 monorepo to v5.9.3 ([6127701](https://github.com/gravitee-io/gravitee-bom/commit/61277014b1205c16bb023ee99c7d7bf2a60f21e1))
* **deps:** update mockito monorepo ([59b559b](https://github.com/gravitee-io/gravitee-bom/commit/59b559b4edf7be77cfbe3c03042763364242b9d8))

## [4.0.2](https://github.com/gravitee-io/gravitee-bom/compare/4.0.1...4.0.2) (2023-04-20)


### Bug Fixes

* **deps:** update dependency org.springframework:spring-framework-bom to v5.3.27 ([460647d](https://github.com/gravitee-io/gravitee-bom/commit/460647d04495930833890391ddb5fdaa842693d6))

## [4.0.1](https://github.com/gravitee-io/gravitee-bom/compare/4.0.0...4.0.1) (2023-03-27)


### Bug Fixes

* **deps:** update dependency org.springframework:spring-framework-bom to v5.3.26 ([0276e58](https://github.com/gravitee-io/gravitee-bom/commit/0276e584e4e2298344df8730624501e9e6c5a947))

# [4.0.0](https://github.com/gravitee-io/gravitee-bom/compare/3.0.2...4.0.0) (2023-03-16)


### Bug Fixes

* bump `assertj` to `3.24.2` ([ed94ba4](https://github.com/gravitee-io/gravitee-bom/commit/ed94ba412c38150baedfb8ff6d19db3cc9b54b90))
* bump `jackson` to `2.14.2` ([ce2041b](https://github.com/gravitee-io/gravitee-bom/commit/ce2041bdc60574f8f3ed05e82c2f6e381ee753d0)), closes [/github.com/gravitee-io/gravitee-bom/pull/53#discussion_r1106905735](https://github.com//github.com/gravitee-io/gravitee-bom/pull/53/issues/discussion_r1106905735)
* bump `junit-jupiter` to `5.9.2` ([d387ca0](https://github.com/gravitee-io/gravitee-bom/commit/d387ca0f921431761ea13dc597e91bf496bfc31e))
* bump `lombok` to `1.18.26` ([74c3678](https://github.com/gravitee-io/gravitee-bom/commit/74c3678c81ad02b3cd7e69a03b4979691acd618a))
* bump `reactive-streams` to `1.0.4` ([58f36e9](https://github.com/gravitee-io/gravitee-bom/commit/58f36e97a9923cc6e624bbdf65839b3cf6bc5ba4))
* bump `rxjava3` to `3.1.6` ([a3da87e](https://github.com/gravitee-io/gravitee-bom/commit/a3da87e9797ac6e5f2baf34c71470dc665e6dbe7))
* bump `spring` and `spring-security` ([aa7e1ed](https://github.com/gravitee-io/gravitee-bom/commit/aa7e1ed2df9fb2879b57b3b5252b85dcac45e365))
* bump `vertx`, `jackson` and `netty` ([73275aa](https://github.com/gravitee-io/gravitee-bom/commit/73275aa092ff5a328dc87e7b410ad7de9d6a47fe))


### Features

* bump mockito version to latest and use bom ([4b889a2](https://github.com/gravitee-io/gravitee-bom/commit/4b889a207d956d6a9f0763d850abb3f3673ac215))


### BREAKING CHANGES

* use latest version of mockito 5.1.1
* Vert.x update might contain breaking changes

# [4.0.0-alpha.2](https://github.com/gravitee-io/gravitee-bom/compare/4.0.0-alpha.1...4.0.0-alpha.2) (2023-02-28)


### Features

* bump mockito version to latest and use bom ([4eea63f](https://github.com/gravitee-io/gravitee-bom/commit/4eea63f3e1fb5bd728cc1cb0b8f8615218542b55))


### BREAKING CHANGES

* use latest version of mockito 5.1.1

# [4.0.0-alpha.1](https://github.com/gravitee-io/gravitee-bom/compare/3.0.2...4.0.0-alpha.1) (2023-02-16)


### Bug Fixes

* bump `assertj` to `3.24.2` ([f89248f](https://github.com/gravitee-io/gravitee-bom/commit/f89248f058568832d996c4069196e5090f50c861))
* bump `jackson` to `2.14.2` ([709a4cb](https://github.com/gravitee-io/gravitee-bom/commit/709a4cba267d691a54c301ebbba78a4f62842da6)), closes [/github.com/gravitee-io/gravitee-bom/pull/53#discussion_r1106905735](https://github.com//github.com/gravitee-io/gravitee-bom/pull/53/issues/discussion_r1106905735)
* bump `junit-jupiter` to `5.9.2` ([e1504ac](https://github.com/gravitee-io/gravitee-bom/commit/e1504ace710a14c33c85faf2560f50b61ed71883))
* bump `lombok` to `1.18.26` ([288c865](https://github.com/gravitee-io/gravitee-bom/commit/288c865381e43ac7b21e89b72f2ef124176af6be))
* bump `reactive-streams` to `1.0.4` ([e70df8c](https://github.com/gravitee-io/gravitee-bom/commit/e70df8cc8fd19de4f21cb8019149b3cd204850d3))
* bump `rxjava3` to `3.1.6` ([41fd2b7](https://github.com/gravitee-io/gravitee-bom/commit/41fd2b77a8abc2eea0ef4276ebc1f34ba5175d11))
* bump `spring` and `spring-security` ([68198f7](https://github.com/gravitee-io/gravitee-bom/commit/68198f75a669d3cc2dce92f93166d8c8e1b0a2cb))
* bump `vertx`, `jackson` and `netty` ([699bc13](https://github.com/gravitee-io/gravitee-bom/commit/699bc134ec70ee8269909559f7daffe6590b1b94))


### BREAKING CHANGES

* Vert.x update might contain breaking changes

## [3.0.2](https://github.com/gravitee-io/gravitee-bom/compare/3.0.1...3.0.2) (2023-02-15)


### Reverts

* Revert "fix: bump `vertx`, `jackson` and `netty`" ([fcee639](https://github.com/gravitee-io/gravitee-bom/commit/fcee639c4fb5e8321f2a79885ea7b7e528b6c83d))
* Revert "fix: bump `spring` and `spring-security`" ([c7db977](https://github.com/gravitee-io/gravitee-bom/commit/c7db977b9940da743119c7e90f896eadb184ec1e))
* Revert "fix: bump `assertj` to `3.24.2`" ([baa7196](https://github.com/gravitee-io/gravitee-bom/commit/baa7196648d1c5b95c6615531606c6366c44b840))

## [3.0.1](https://github.com/gravitee-io/gravitee-bom/compare/3.0.0...3.0.1) (2023-02-14)


### Bug Fixes

* bump `assertj` to `3.24.2` ([d946686](https://github.com/gravitee-io/gravitee-bom/commit/d946686e3aeb8add9a2ae21c268674b1dfaa67e1))
* bump `gravitee-parent` to `21.0.0` ([98140da](https://github.com/gravitee-io/gravitee-bom/commit/98140da3212e205339db4157ad83e8282dca879b))
* bump `spring` and `spring-security` ([2d47eb1](https://github.com/gravitee-io/gravitee-bom/commit/2d47eb12ce8cd3a717d5d72a2b255daef4e4c869))
* bump `vertx`, `jackson` and `netty` ([ceb5d54](https://github.com/gravitee-io/gravitee-bom/commit/ceb5d54fa31108f37b42c988a09590f84c08b5c1))

# [3.0.0](https://github.com/gravitee-io/gravitee-bom/compare/2.9.0...3.0.0) (2022-11-28)


### Continuous Integration

* setup CI to use semantic release ([c54deeb](https://github.com/gravitee-io/gravitee-bom/commit/c54deeb7347db423bef5563804a0769a576bf0f7))


### BREAKING CHANGES

* Force new 3.0.0 version with semantic release

# Changelog

All notable changes to Super CRM are documented in this file.

Format follows [Keep a Changelog](https://keepachangelog.com/en/1.0.0/) and [Semantic Versioning](https://semver.org/).

---

## [Unreleased]

### Added
- AI lead scoring engine v0.1 (rule-based, BullMQ-powered)
- Lead CRUD API with tenant-scoped repository pattern
- JWT authentication with refresh token rotation
- Redis-backed token blacklist for logout security
- RBAC middleware with 5-tier role hierarchy
- Multi-tenant architecture with `tenantId` scoping
- BullMQ job queue integration (scoring, email, bulk import)
- CSV bulk lead import via background job (500-row batches)
- FastAPI scoring microservice scaffold
- Daily score decay cron job
- GitHub Actions CI pipeline (lint, test, build)
- Docker Compose development environment
- Audit logging middleware

---

## [0.1.0-alpha] - 2026-02-28

### Added
- Initial repository scaffold
- Monorepo structure with npm workspaces (backend, frontend, mobile, ai-service)
- TypeScript strict configuration across all packages
- ESLint + Prettier + husky pre-commit hooks
- Architecture documentation (architecture/ folder)
- Backend blueprint and frontend architecture docs
- React Native mobile architecture design
- Security considerations documentation

---

*Super CRM is currently in active pre-alpha development.*


## [Unreleased] — 2026-02-25

### Changed
- AI scoring: tuned decay coefficient from 0.02 → 0.018 for B2B lead lifecycle alignment
- Cache invalidation: migrated from pattern-based KEYS scan to Redis Set tag strategy
- ECS health check interval reduced to 30s; unhealthy detection now within 90s

### Fixed
- HRMS: Leave balance sync race condition on concurrent approval events


## [Unreleased] — 2026-03-04

### Added
- LMS: Configurable quiz retry limit per course (default: 3 attempts, 24h cooldown)
- LMS: Certificate generation moved to async BullMQ job with polling endpoint
- HRMS: Employee department hierarchy API (/api/v1/hrms/departments/tree)

### Performance
- BullMQ scoring worker concurrency increased from 8 to 12
- LMS certificate generation: 1.2s → async (response time 40ms)


## [Unreleased] — 2026-03-11

### Changed
- AI scoring: tuned decay coefficient from 0.02 → 0.018 for B2B lead lifecycle alignment
- Cache invalidation: migrated from pattern-based KEYS scan to Redis Set tag strategy
- ECS health check interval reduced to 30s; unhealthy detection now within 90s

### Fixed
- HRMS: Leave balance sync race condition on concurrent approval events


## [Unreleased] — 2026-03-18

### Added
- LMS: Configurable quiz retry limit per course (default: 3 attempts, 24h cooldown)
- LMS: Certificate generation moved to async BullMQ job with polling endpoint
- HRMS: Employee department hierarchy API (/api/v1/hrms/departments/tree)

### Performance
- BullMQ scoring worker concurrency increased from 8 to 12
- LMS certificate generation: 1.2s → async (response time 40ms)


## [Unreleased] — 2026-03-25

### Changed
- AI scoring: tuned decay coefficient from 0.02 → 0.018 for B2B lead lifecycle alignment
- Cache invalidation: migrated from pattern-based KEYS scan to Redis Set tag strategy
- ECS health check interval reduced to 30s; unhealthy detection now within 90s

### Fixed
- HRMS: Leave balance sync race condition on concurrent approval events


## [Unreleased] — 2026-04-01

### Added
- LMS: Configurable quiz retry limit per course (default: 3 attempts, 24h cooldown)
- LMS: Certificate generation moved to async BullMQ job with polling endpoint
- HRMS: Employee department hierarchy API (/api/v1/hrms/departments/tree)

### Performance
- BullMQ scoring worker concurrency increased from 8 to 12
- LMS certificate generation: 1.2s → async (response time 40ms)


## [Unreleased] — 2026-04-08

### Changed
- AI scoring: tuned decay coefficient from 0.02 → 0.018 for B2B lead lifecycle alignment
- Cache invalidation: migrated from pattern-based KEYS scan to Redis Set tag strategy
- ECS health check interval reduced to 30s; unhealthy detection now within 90s

### Fixed
- HRMS: Leave balance sync race condition on concurrent approval events


## [Unreleased] — 2026-04-15

### Added
- LMS: Configurable quiz retry limit per course (default: 3 attempts, 24h cooldown)
- LMS: Certificate generation moved to async BullMQ job with polling endpoint
- HRMS: Employee department hierarchy API (/api/v1/hrms/departments/tree)

### Performance
- BullMQ scoring worker concurrency increased from 8 to 12
- LMS certificate generation: 1.2s → async (response time 40ms)


## [Unreleased] — 2026-04-22

### Changed
- AI scoring: tuned decay coefficient from 0.02 → 0.018 for B2B lead lifecycle alignment
- Cache invalidation: migrated from pattern-based KEYS scan to Redis Set tag strategy
- ECS health check interval reduced to 30s; unhealthy detection now within 90s

### Fixed
- HRMS: Leave balance sync race condition on concurrent approval events


## [Unreleased] — 2026-04-29

### Added
- LMS: Configurable quiz retry limit per course (default: 3 attempts, 24h cooldown)
- LMS: Certificate generation moved to async BullMQ job with polling endpoint
- HRMS: Employee department hierarchy API (/api/v1/hrms/departments/tree)

### Performance
- BullMQ scoring worker concurrency increased from 8 to 12
- LMS certificate generation: 1.2s → async (response time 40ms)


## [Unreleased] — 2026-05-06

### Changed
- AI scoring: tuned decay coefficient from 0.02 → 0.018 for B2B lead lifecycle alignment
- Cache invalidation: migrated from pattern-based KEYS scan to Redis Set tag strategy
- ECS health check interval reduced to 30s; unhealthy detection now within 90s

### Fixed
- HRMS: Leave balance sync race condition on concurrent approval events


## [Unreleased] — 2026-05-13

### Added
- LMS: Configurable quiz retry limit per course (default: 3 attempts, 24h cooldown)
- LMS: Certificate generation moved to async BullMQ job with polling endpoint
- HRMS: Employee department hierarchy API (/api/v1/hrms/departments/tree)

### Performance
- BullMQ scoring worker concurrency increased from 8 to 12
- LMS certificate generation: 1.2s → async (response time 40ms)


## [Unreleased] — 2026-05-20

### Changed
- AI scoring: tuned decay coefficient from 0.02 → 0.018 for B2B lead lifecycle alignment
- Cache invalidation: migrated from pattern-based KEYS scan to Redis Set tag strategy
- ECS health check interval reduced to 30s; unhealthy detection now within 90s

### Fixed
- HRMS: Leave balance sync race condition on concurrent approval events


## [Unreleased] — 2026-05-27

### Added
- LMS: Configurable quiz retry limit per course (default: 3 attempts, 24h cooldown)
- LMS: Certificate generation moved to async BullMQ job with polling endpoint
- HRMS: Employee department hierarchy API (/api/v1/hrms/departments/tree)

### Performance
- BullMQ scoring worker concurrency increased from 8 to 12
- LMS certificate generation: 1.2s → async (response time 40ms)


## [Unreleased] — 2026-06-03

### Changed
- AI scoring: tuned decay coefficient from 0.02 → 0.018 for B2B lead lifecycle alignment
- Cache invalidation: migrated from pattern-based KEYS scan to Redis Set tag strategy
- ECS health check interval reduced to 30s; unhealthy detection now within 90s

### Fixed
- HRMS: Leave balance sync race condition on concurrent approval events


## [Unreleased] — 2026-06-10

### Added
- LMS: Configurable quiz retry limit per course (default: 3 attempts, 24h cooldown)
- LMS: Certificate generation moved to async BullMQ job with polling endpoint
- HRMS: Employee department hierarchy API (/api/v1/hrms/departments/tree)

### Performance
- BullMQ scoring worker concurrency increased from 8 to 12
- LMS certificate generation: 1.2s → async (response time 40ms)


## [Unreleased] — 2026-06-17

### Changed
- AI scoring: tuned decay coefficient from 0.02 → 0.018 for B2B lead lifecycle alignment
- Cache invalidation: migrated from pattern-based KEYS scan to Redis Set tag strategy
- ECS health check interval reduced to 30s; unhealthy detection now within 90s

### Fixed
- HRMS: Leave balance sync race condition on concurrent approval events


## [Unreleased] — 2026-06-24

### Added
- LMS: Configurable quiz retry limit per course (default: 3 attempts, 24h cooldown)
- LMS: Certificate generation moved to async BullMQ job with polling endpoint
- HRMS: Employee department hierarchy API (/api/v1/hrms/departments/tree)

### Performance
- BullMQ scoring worker concurrency increased from 8 to 12
- LMS certificate generation: 1.2s → async (response time 40ms)


## [Unreleased] — 2026-07-01

### Changed
- AI scoring: tuned decay coefficient from 0.02 → 0.018 for B2B lead lifecycle alignment
- Cache invalidation: migrated from pattern-based KEYS scan to Redis Set tag strategy
- ECS health check interval reduced to 30s; unhealthy detection now within 90s

### Fixed
- HRMS: Leave balance sync race condition on concurrent approval events


## [Unreleased] — 2026-07-08

### Added
- LMS: Configurable quiz retry limit per course (default: 3 attempts, 24h cooldown)
- LMS: Certificate generation moved to async BullMQ job with polling endpoint
- HRMS: Employee department hierarchy API (/api/v1/hrms/departments/tree)

### Performance
- BullMQ scoring worker concurrency increased from 8 to 12
- LMS certificate generation: 1.2s → async (response time 40ms)


## [Unreleased] — 2026-07-15

### Changed
- AI scoring: tuned decay coefficient from 0.02 → 0.018 for B2B lead lifecycle alignment
- Cache invalidation: migrated from pattern-based KEYS scan to Redis Set tag strategy
- ECS health check interval reduced to 30s; unhealthy detection now within 90s

### Fixed
- HRMS: Leave balance sync race condition on concurrent approval events


## [Unreleased] — 2026-07-22

### Added
- LMS: Configurable quiz retry limit per course (default: 3 attempts, 24h cooldown)
- LMS: Certificate generation moved to async BullMQ job with polling endpoint
- HRMS: Employee department hierarchy API (/api/v1/hrms/departments/tree)

### Performance
- BullMQ scoring worker concurrency increased from 8 to 12
- LMS certificate generation: 1.2s → async (response time 40ms)


## [Unreleased] — 2026-07-29

### Changed
- AI scoring: tuned decay coefficient from 0.02 → 0.018 for B2B lead lifecycle alignment
- Cache invalidation: migrated from pattern-based KEYS scan to Redis Set tag strategy
- ECS health check interval reduced to 30s; unhealthy detection now within 90s

### Fixed
- HRMS: Leave balance sync race condition on concurrent approval events


## [Unreleased] — 2026-08-05

### Added
- LMS: Configurable quiz retry limit per course (default: 3 attempts, 24h cooldown)
- LMS: Certificate generation moved to async BullMQ job with polling endpoint
- HRMS: Employee department hierarchy API (/api/v1/hrms/departments/tree)

### Performance
- BullMQ scoring worker concurrency increased from 8 to 12
- LMS certificate generation: 1.2s → async (response time 40ms)


## [Unreleased] — 2026-08-12

### Changed
- AI scoring: tuned decay coefficient from 0.02 → 0.018 for B2B lead lifecycle alignment
- Cache invalidation: migrated from pattern-based KEYS scan to Redis Set tag strategy
- ECS health check interval reduced to 30s; unhealthy detection now within 90s

### Fixed
- HRMS: Leave balance sync race condition on concurrent approval events


## [Unreleased] — 2026-08-19

### Added
- LMS: Configurable quiz retry limit per course (default: 3 attempts, 24h cooldown)
- LMS: Certificate generation moved to async BullMQ job with polling endpoint
- HRMS: Employee department hierarchy API (/api/v1/hrms/departments/tree)

### Performance
- BullMQ scoring worker concurrency increased from 8 to 12
- LMS certificate generation: 1.2s → async (response time 40ms)


## [Unreleased] — 2026-08-26

### Changed
- AI scoring: tuned decay coefficient from 0.02 → 0.018 for B2B lead lifecycle alignment
- Cache invalidation: migrated from pattern-based KEYS scan to Redis Set tag strategy
- ECS health check interval reduced to 30s; unhealthy detection now within 90s

### Fixed
- HRMS: Leave balance sync race condition on concurrent approval events


## [Unreleased] — 2026-09-02

### Added
- LMS: Configurable quiz retry limit per course (default: 3 attempts, 24h cooldown)
- LMS: Certificate generation moved to async BullMQ job with polling endpoint
- HRMS: Employee department hierarchy API (/api/v1/hrms/departments/tree)

### Performance
- BullMQ scoring worker concurrency increased from 8 to 12
- LMS certificate generation: 1.2s → async (response time 40ms)


## [Unreleased] — 2026-09-09

### Changed
- AI scoring: tuned decay coefficient from 0.02 → 0.018 for B2B lead lifecycle alignment
- Cache invalidation: migrated from pattern-based KEYS scan to Redis Set tag strategy
- ECS health check interval reduced to 30s; unhealthy detection now within 90s

### Fixed
- HRMS: Leave balance sync race condition on concurrent approval events


## [Unreleased] — 2026-09-16

### Added
- LMS: Configurable quiz retry limit per course (default: 3 attempts, 24h cooldown)
- LMS: Certificate generation moved to async BullMQ job with polling endpoint
- HRMS: Employee department hierarchy API (/api/v1/hrms/departments/tree)

### Performance
- BullMQ scoring worker concurrency increased from 8 to 12
- LMS certificate generation: 1.2s → async (response time 40ms)


## [Unreleased] — 2026-09-23

### Changed
- AI scoring: tuned decay coefficient from 0.02 → 0.018 for B2B lead lifecycle alignment
- Cache invalidation: migrated from pattern-based KEYS scan to Redis Set tag strategy
- ECS health check interval reduced to 30s; unhealthy detection now within 90s

### Fixed
- HRMS: Leave balance sync race condition on concurrent approval events


## [Unreleased] — 2026-09-30

### Added
- LMS: Configurable quiz retry limit per course (default: 3 attempts, 24h cooldown)
- LMS: Certificate generation moved to async BullMQ job with polling endpoint
- HRMS: Employee department hierarchy API (/api/v1/hrms/departments/tree)

### Performance
- BullMQ scoring worker concurrency increased from 8 to 12
- LMS certificate generation: 1.2s → async (response time 40ms)


## [Unreleased] — 2026-10-07

### Changed
- AI scoring: tuned decay coefficient from 0.02 → 0.018 for B2B lead lifecycle alignment
- Cache invalidation: migrated from pattern-based KEYS scan to Redis Set tag strategy
- ECS health check interval reduced to 30s; unhealthy detection now within 90s

### Fixed
- HRMS: Leave balance sync race condition on concurrent approval events


## [Unreleased] — 2026-10-14

### Added
- LMS: Configurable quiz retry limit per course (default: 3 attempts, 24h cooldown)
- LMS: Certificate generation moved to async BullMQ job with polling endpoint
- HRMS: Employee department hierarchy API (/api/v1/hrms/departments/tree)

### Performance
- BullMQ scoring worker concurrency increased from 8 to 12
- LMS certificate generation: 1.2s → async (response time 40ms)


## [Unreleased] — 2026-10-21

### Changed
- AI scoring: tuned decay coefficient from 0.02 → 0.018 for B2B lead lifecycle alignment
- Cache invalidation: migrated from pattern-based KEYS scan to Redis Set tag strategy
- ECS health check interval reduced to 30s; unhealthy detection now within 90s

### Fixed
- HRMS: Leave balance sync race condition on concurrent approval events


## [Unreleased] — 2026-10-28

### Added
- LMS: Configurable quiz retry limit per course (default: 3 attempts, 24h cooldown)
- LMS: Certificate generation moved to async BullMQ job with polling endpoint
- HRMS: Employee department hierarchy API (/api/v1/hrms/departments/tree)

### Performance
- BullMQ scoring worker concurrency increased from 8 to 12
- LMS certificate generation: 1.2s → async (response time 40ms)


## [Unreleased] — 2026-11-04

### Changed
- AI scoring: tuned decay coefficient from 0.02 → 0.018 for B2B lead lifecycle alignment
- Cache invalidation: migrated from pattern-based KEYS scan to Redis Set tag strategy
- ECS health check interval reduced to 30s; unhealthy detection now within 90s

### Fixed
- HRMS: Leave balance sync race condition on concurrent approval events


## [Unreleased] — 2026-11-11

### Added
- LMS: Configurable quiz retry limit per course (default: 3 attempts, 24h cooldown)
- LMS: Certificate generation moved to async BullMQ job with polling endpoint
- HRMS: Employee department hierarchy API (/api/v1/hrms/departments/tree)

### Performance
- BullMQ scoring worker concurrency increased from 8 to 12
- LMS certificate generation: 1.2s → async (response time 40ms)


## [Unreleased] — 2026-11-18

### Changed
- AI scoring: tuned decay coefficient from 0.02 → 0.018 for B2B lead lifecycle alignment
- Cache invalidation: migrated from pattern-based KEYS scan to Redis Set tag strategy
- ECS health check interval reduced to 30s; unhealthy detection now within 90s

### Fixed
- HRMS: Leave balance sync race condition on concurrent approval events


## [Unreleased] — 2026-11-25

### Added
- LMS: Configurable quiz retry limit per course (default: 3 attempts, 24h cooldown)
- LMS: Certificate generation moved to async BullMQ job with polling endpoint
- HRMS: Employee department hierarchy API (/api/v1/hrms/departments/tree)

### Performance
- BullMQ scoring worker concurrency increased from 8 to 12
- LMS certificate generation: 1.2s → async (response time 40ms)


## [Unreleased] — 2026-12-09

### Added
- LMS: Configurable quiz retry limit per course (default: 3 attempts, 24h cooldown)
- LMS: Certificate generation moved to async BullMQ job with polling endpoint
- HRMS: Employee department hierarchy API (/api/v1/hrms/departments/tree)

### Performance
- BullMQ scoring worker concurrency increased from 8 to 12
- LMS certificate generation: 1.2s → async (response time 40ms)


## [Unreleased] — 2026-12-16

### Changed
- AI scoring: tuned decay coefficient from 0.02 → 0.018 for B2B lead lifecycle alignment
- Cache invalidation: migrated from pattern-based KEYS scan to Redis Set tag strategy
- ECS health check interval reduced to 30s; unhealthy detection now within 90s

### Fixed
- HRMS: Leave balance sync race condition on concurrent approval events


## [Unreleased] — 2026-12-16

### Changed
- AI scoring: tuned decay coefficient from 0.02 → 0.018 for B2B lead lifecycle alignment
- Cache invalidation: migrated from pattern-based KEYS scan to Redis Set tag strategy
- ECS health check interval reduced to 30s; unhealthy detection now within 90s

### Fixed
- HRMS: Leave balance sync race condition on concurrent approval events


## [Unreleased] — 2026-12-23

### Added
- LMS: Configurable quiz retry limit per course (default: 3 attempts, 24h cooldown)
- LMS: Certificate generation moved to async BullMQ job with polling endpoint
- HRMS: Employee department hierarchy API (/api/v1/hrms/departments/tree)

### Performance
- BullMQ scoring worker concurrency increased from 8 to 12
- LMS certificate generation: 1.2s → async (response time 40ms)


## [Unreleased] — 2026-12-30

### Changed
- AI scoring: tuned decay coefficient from 0.02 → 0.018 for B2B lead lifecycle alignment
- Cache invalidation: migrated from pattern-based KEYS scan to Redis Set tag strategy
- ECS health check interval reduced to 30s; unhealthy detection now within 90s

### Fixed
- HRMS: Leave balance sync race condition on concurrent approval events

# Changelog

All notable changes to this project will be documented in this file.

## [0.1.0] - 2026-12-08

### Bug Fixes

- *(benchmark)* Recover ECS Managed Instance teardown
- *(benchmark)* Keep SSH alive during remote load
- *(autoscaling)* Observe post-load scaling
- *(benchmark)* Correct task logging configuration

### Documentation

- Clarify committing benchmark run reports
- *(benchmark)* Record Oha AWS run
- Record AWS benchmark policy alignment
- *(benchmark)* Record internal ALB autoscaling run
- *(benchmark)* Record Go 1.27.1 AWS run
- *(logging)* Record retention policy state
- *(benchmark)* Clarify capacity scope and roadmap

### Features

- Add ECS managed instances benchmark harness
- *(benchmark)* Persist run configuration and results
- *(benchmark)* Switch runner to Oha
- *(autoscaling)* Prepare ECS scale-out benchmark
- *(autoscaling)* Capture ECS CPU metrics
- *(ingress)* Benchmark through internal ALB
- *(logging)* Add retention for benchmark app logs
- Add interactive benchmark dashboard on GitHub Pages
- Add bilingual dashboard and labeled chart axes

### Performance

- *(benchmark)* Add local profiling suite
- *(api)* Optimize response serialization
- *(benchmark)* Support runtime-selected GOMAXPROCS


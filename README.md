<h2 align="center">About Me</h2>

<p align="center">
  <strong>I’m a backend engineer who turns ideas into code. I lead the AI-Driven Development Lifecycle, using AI where it adds value and applying engineering judgment to decide when to trust, challenge, or revise its output. I document the reasoning and trade-offs behind my technical decisions and validate my designs by building and operating the resulting systems.</strong>
</p>

## Tech Stack

<p align="center">
  <img alt="Java" src="https://img.shields.io/badge/Java-E76F00?style=flat-square&amp;logo=openjdk&amp;logoColor=white" />
  <img alt="Kotlin" src="https://img.shields.io/badge/Kotlin-7F52FF?style=flat-square&amp;logo=kotlin&amp;logoColor=white" />
</p>

<p align="center">
  <img alt="Spring Boot" src="https://img.shields.io/badge/Spring%20Boot-43852D?style=flat-square&amp;logo=springboot&amp;logoColor=white" />
  <img alt="Spring Data JPA" src="https://img.shields.io/badge/Spring%20Data%20JPA-43852D?style=flat-square&amp;logo=spring&amp;logoColor=white" />
  <img alt="Spring Security" src="https://img.shields.io/badge/Spring%20Security-43852D?style=flat-square&amp;logo=springsecurity&amp;logoColor=white" />
</p>

<p align="center">
  <img alt="JUnit" src="https://img.shields.io/badge/JUnit-25A162?style=flat-square&amp;logo=junit5&amp;logoColor=white" />
</p>

<p align="center">
  <img alt="Kafka" src="https://img.shields.io/badge/Kafka-231F20?style=flat-square&amp;logo=apachekafka&amp;logoColor=white" />
</p>

<p align="center">
  <img alt="MySQL" src="https://img.shields.io/badge/MySQL-4479A1?style=flat-square&amp;logo=mysql&amp;logoColor=white" />
  <img alt="PostgreSQL" src="https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&amp;logo=postgresql&amp;logoColor=white" />
  <img alt="Redis" src="https://img.shields.io/badge/Redis-DC382D?style=flat-square&amp;logo=redis&amp;logoColor=white" />
  <img alt="OpenSearch" src="https://img.shields.io/badge/OpenSearch-005EB8?style=flat-square&amp;logo=opensearch&amp;logoColor=white" />
</p>

<p align="center">
  <img alt="AWS" src="https://img.shields.io/badge/AWS-232F3E?style=flat-square&amp;logo=data%3Aimage%2Fpng%3Bbase64%2CiVBORw0KGgoAAAANSUhEUgAAAA4AAAAOCAYAAAAfSC3RAAAABmJLR0QA%2FwD%2FAP%2BgvaeTAAABMUlEQVQokcXRPUuXARTG4es8PmbWYBSIGPQ22FJIBNUiGIjwj4YGd2kQ60s09A1qysKW5hBJ2iMChaYgqEEaJck0aGgI74aeKCRwiu7lvMHhPr%2FDf1GSoSRjSfqSHErSdPlgNz%2FcxdNJRqGSHMFdfME41vAWBzFbVb0kq3iCC%2FiIe01V7WAJ73ASz3AVV7Cd5BxeYxANnlbVpiS9JI%2BTXEzyprO0nORRkttJFpNMdf3LSVaS9Bp8xSnc6KwfxQds4yWu40WSOUyhxeYvOMMdoLar%2B5Mc2AOmL8nZJEM%2F4Twwo7yqeRv70l9wXswok5X7Bgy4gzPKiliteeu%2FX6U8NKJMYNqu5xqX6o9tJ8Qt5RrG8BnBMbzHsu8WtbbE8fIXZUG%2FXcNapfWpbvq23xn%2FXj8AmCaprlIJCGEAAAAASUVORK5CYII%3D" />
  <img alt="Docker" src="https://img.shields.io/badge/Docker-086DD7?style=flat-square&amp;logo=docker&amp;logoColor=white" />
  <img alt="Kubernetes" src="https://img.shields.io/badge/Kubernetes-326CE5?style=flat-square&amp;logo=kubernetes&amp;logoColor=white" />
</p>

<p align="center">
  <img alt="AWS CDK" src="https://img.shields.io/badge/AWS%20CDK-232F3E?style=flat-square&amp;logo=data%3Aimage%2Fpng%3Bbase64%2CiVBORw0KGgoAAAANSUhEUgAAAA4AAAAOCAYAAAAfSC3RAAAABmJLR0QA%2FwD%2FAP%2BgvaeTAAABVUlEQVQokX2QP0ubcRSFn2siSAaNWCGCs9hZFME%2F0EHEOjjoJxD8AraDIIj4BVQodCxd7CLd7NwmIJjSUjoGRQQVlyKlYmiNPF1%2BgZfw4oULl4dzuJwDOaNOqDX1izqep%2Bk0PFPfqXV1Sp1O93t18Cnjpvqgbqu9ap%2B6o%2F5TN7Parg5vAXgNtIDvwDfgb2KFrLCY8%2FhPROyrdwARsaeuAuVcozoEzAK%2F1I8ZXgbmgQG1EhE3AF1qt%2FoKqAIHwAnwFXgJLKS7DnwAauq62k0Kf69OZ76sqI9plzN8Vm2qW6HuAgG8AI6BfmAYaKTyRoAL4DcwCdSAZrvVz8AYUALOgRngJ%2FADmErGnqSpZsspRkRLPQMuI0KV1KpqA7iPiMc2LwJHwFu1lMmyCKyl%2BzSbEdgA3rRBRT1Ub9Ur9ZP6XB1Vj9TrtFV1jM5Rl9T5HD6nLqvRZv8BLOgIFgbtOkYAAAAASUVORK5CYII%3D" />
  <img alt="Terraform" src="https://img.shields.io/badge/Terraform-844FBA?style=flat-square&amp;logo=terraform&amp;logoColor=white" />
</p>

## Projects

### [order-system](https://github.com/dnwls16071/order-system)

- Separated order intake from inventory updates with RabbitMQ so the API could respond as soon as it published the order message.
- Used MySQL named locks to process orders from the same customer sequentially and JPA pessimistic locking to protect inventory during concurrent orders.
- Recorded **about 2,230 TPS** in a k6 test with 4,000 virtual users and verified that stock for the test product fell by the expected 4,000 units. [Load test results](https://github.com/dnwls16071/order-system#-k6-성능-테스트-결과)

### [query-performance](https://github.com/dnwls16071/query-performance)

- Added Redis cache-aside to the product listing API so repeat requests could reuse cached results.
- Set up a test to compare SQL execution and HTTP response times for cache hits and misses. Cache hits bypass MySQL.
- Set a 50-second cache TTL so the first request after expiration reloads the product list from MySQL.

## Pinned Repository

<a href="https://github.com/dnwls16071/backend-engineering-handbook">
  <img src="https://github-stats-extended.vercel.app/api/pin/?username=dnwls16071&amp;repo=backend-engineering-handbook&amp;hide_border=true&amp;theme=react&amp;v=about-20261126" alt="backend-engineering-handbook repository">
</a>

## Technical Docs

<!-- RECENT_HANDBOOK_DOCS:START -->
- [MySQL 외래 키와 참조 무결성](https://github.com/dnwls16071/backend-engineering-handbook/blob/main/%EB%8D%B0%EC%9D%B4%ED%84%B0%20%EC%A0%80%EC%9E%A5%EC%86%8C/mysql/23_MySQL%20%EC%99%B8%EB%9E%98%20%ED%82%A4%EC%99%80%20%EC%B0%B8%EC%A1%B0%20%EB%AC%B4%EA%B2%B0%EC%84%B1.md)
- [과부하 대응을 위한 확장, 대기와 요청 거절 전략](https://github.com/dnwls16071/backend-engineering-handbook/blob/main/%EC%8B%9C%EC%8A%A4%ED%85%9C%20%EC%84%A4%EA%B3%84/%EC%95%84%ED%82%A4%ED%85%8D%EC%B2%98%20%EC%84%B1%EB%8A%A5%20%EC%84%A4%EA%B3%84/20_%EA%B3%BC%EB%B6%80%ED%95%98%20%EB%8C%80%EC%9D%91%EC%9D%84%20%EC%9C%84%ED%95%9C%20%ED%99%95%EC%9E%A5%2C%20%EB%8C%80%EA%B8%B0%EC%99%80%20%EC%9A%94%EC%B2%AD%20%EA%B1%B0%EC%A0%88%20%EC%A0%84%EB%9E%B5.md)
- [Google SRE의 과부하 제어와 요청 우선순위](https://github.com/dnwls16071/backend-engineering-handbook/blob/main/%EC%8B%9C%EC%8A%A4%ED%85%9C%20%EC%84%A4%EA%B3%84/%EC%95%84%ED%82%A4%ED%85%8D%EC%B2%98%20%EC%84%B1%EB%8A%A5%20%EC%84%A4%EA%B3%84/33_Google%20SRE%EC%9D%98%20%EA%B3%BC%EB%B6%80%ED%95%98%20%EC%A0%9C%EC%96%B4%EC%99%80%20%EC%9A%94%EC%B2%AD%20%EC%9A%B0%EC%84%A0%EC%88%9C%EC%9C%84.md)
- [요청당 처리 비용 절감과 실행 시간 제한](https://github.com/dnwls16071/backend-engineering-handbook/blob/main/%EC%8B%9C%EC%8A%A4%ED%85%9C%20%EC%84%A4%EA%B3%84/%EC%95%84%ED%82%A4%ED%85%8D%EC%B2%98%20%EC%84%B1%EB%8A%A5%20%EC%84%A4%EA%B3%84/11_%EC%9A%94%EC%B2%AD%EB%8B%B9%20%EC%B2%98%EB%A6%AC%20%EB%B9%84%EC%9A%A9%20%EC%A0%88%EA%B0%90%EA%B3%BC%20%EC%8B%A4%ED%96%89%20%EC%8B%9C%EA%B0%84%20%EC%A0%9C%ED%95%9C.md)
- [조회 성능 최적화를 위한 페이징, 프로젝션과 실행 계획 분석](https://github.com/dnwls16071/backend-engineering-handbook/blob/main/%EB%8D%B0%EC%9D%B4%ED%84%B0%20%EC%A0%91%EA%B7%BC/high-performance-spring-persistence/07_%EC%A1%B0%ED%9A%8C%20%EC%84%B1%EB%8A%A5%20%EC%B5%9C%EC%A0%81%ED%99%94%EB%A5%BC%20%EC%9C%84%ED%95%9C%20%ED%8E%98%EC%9D%B4%EC%A7%95%2C%20%ED%94%84%EB%A1%9C%EC%A0%9D%EC%85%98%EA%B3%BC%20%EC%8B%A4%ED%96%89%20%EA%B3%84%ED%9A%8D%20%EB%B6%84%EC%84%9D.md)
- [객체와 의존 관계의 이해](https://github.com/dnwls16071/backend-engineering-handbook/blob/main/%EC%8A%A4%ED%94%84%EB%A7%81/%ED%86%A0%EB%B9%84%EC%9D%98%20%EC%8A%A4%ED%94%84%EB%A7%81/01_%EA%B0%9D%EC%B2%B4%EC%99%80%20%EC%9D%98%EC%A1%B4%20%EA%B4%80%EA%B3%84%EC%9D%98%20%EC%9D%B4%ED%95%B4.md)
- [사용자·상품·주문 서비스의 API 및 저장소 설계](https://github.com/dnwls16071/backend-engineering-handbook/blob/main/%EC%8A%A4%ED%94%84%EB%A7%81/spring-cloud/07_%EC%82%AC%EC%9A%A9%EC%9E%90%C2%B7%EC%83%81%ED%92%88%C2%B7%EC%A3%BC%EB%AC%B8%20%EC%84%9C%EB%B9%84%EC%8A%A4%EC%9D%98%20API%20%EB%B0%8F%20%EC%A0%80%EC%9E%A5%EC%86%8C%20%EC%84%A4%EA%B3%84.md)
<!-- RECENT_HANDBOOK_DOCS:END -->

## GitHub Activity

<img src="https://github-stats-extended.vercel.app/api?username=dnwls16071&amp;show_icons=true&amp;include_all_commits=true&amp;rank_icon=github&amp;hide_border=true&amp;theme=react" alt="dnwls16071 GitHub 활동 통계">

## Problem Solving

[![Baekjoon rank on solved.ac](https://mazassumnida.wtf/api/v2/generate_badge?boj=dnwls16071)](https://solved.ac/profile/dnwls16071)

## Contact

- [GitHub](https://github.com/dnwls16071)
- [dnwls16071@gmail.com](mailto:dnwls16071@gmail.com)

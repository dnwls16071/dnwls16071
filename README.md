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
- [4+1 뷰 모델을 활용한 아키텍처 설명](https://github.com/dnwls16071/backend-engineering-handbook/blob/main/%EC%8B%9C%EC%8A%A4%ED%85%9C%20%EC%84%A4%EA%B3%84/%EC%95%84%ED%82%A4%ED%85%8D%EC%B2%98%20%EB%AC%B8%EC%84%9C%ED%99%94%EC%99%80%20%ED%8F%89%EA%B0%80/01_4%2B1%20%EB%B7%B0%20%EB%AA%A8%EB%8D%B8%EC%9D%84%20%ED%99%9C%EC%9A%A9%ED%95%9C%20%EC%95%84%ED%82%A4%ED%85%8D%EC%B2%98%20%EC%84%A4%EB%AA%85.md)
- [Redis Sorted Set을 활용한 인기 검색어 상위 10개 조회](https://github.com/dnwls16071/backend-engineering-handbook/blob/main/%EB%8D%B0%EC%9D%B4%ED%84%B0%20%EC%A0%80%EC%9E%A5%EC%86%8C/redis/06_Redis%20Sorted%20Set%EC%9D%84%20%ED%99%9C%EC%9A%A9%ED%95%9C%20%EC%9D%B8%EA%B8%B0%20%EA%B2%80%EC%83%89%EC%96%B4%20%EC%83%81%EC%9C%84%2010%EA%B0%9C%20%EC%A1%B0%ED%9A%8C.md)
- [동적 설정의 버전 관리와 점진적 배포](https://github.com/dnwls16071/backend-engineering-handbook/blob/main/%EC%8B%9C%EC%8A%A4%ED%85%9C%20%EC%84%A4%EA%B3%84/%EB%8C%80%EA%B7%9C%EB%AA%A8%20%EC%8B%9C%EC%8A%A4%ED%85%9C%20%EC%84%A4%EA%B3%84/06_%EB%8F%99%EC%A0%81%20%EC%84%A4%EC%A0%95%EC%9D%98%20%EB%B2%84%EC%A0%84%20%EA%B4%80%EB%A6%AC%EC%99%80%20%EC%A0%90%EC%A7%84%EC%A0%81%20%EB%B0%B0%ED%8F%AC.md)
- [포인트 처리 결과에 따른 주문 완료와 보상](https://github.com/dnwls16071/backend-engineering-handbook/blob/main/%EC%8B%9C%EC%8A%A4%ED%85%9C%20%EC%84%A4%EA%B3%84/%EB%B6%84%EC%82%B0%20%ED%8A%B8%EB%9E%9C%EC%9E%AD%EC%85%98/43_%ED%8F%AC%EC%9D%B8%ED%8A%B8%20%EC%B2%98%EB%A6%AC%20%EA%B2%B0%EA%B3%BC%EC%97%90%20%EB%94%B0%EB%A5%B8%20%EC%A3%BC%EB%AC%B8%20%EC%99%84%EB%A3%8C%EC%99%80%20%EB%B3%B4%EC%83%81.md)
- [자바 입출력 스트림과 문자 인코딩](https://github.com/dnwls16071/backend-engineering-handbook/blob/main/JVM/%EC%9E%90%EB%B0%94%20%EB%82%B4%EB%B6%80%20%EB%8F%99%EC%9E%91/15_%EC%9E%90%EB%B0%94%20%EC%9E%85%EC%B6%9C%EB%A0%A5%20%EC%8A%A4%ED%8A%B8%EB%A6%BC%EA%B3%BC%20%EB%AC%B8%EC%9E%90%20%EC%9D%B8%EC%BD%94%EB%94%A9.md)
- [지속성 워크플로를 활용한 트래픽 급증 대응](https://github.com/dnwls16071/backend-engineering-handbook/blob/main/%EC%8B%9C%EC%8A%A4%ED%85%9C%20%EC%84%A4%EA%B3%84/%EB%8C%80%EC%9A%A9%EB%9F%89%20%EC%9D%B4%EB%B2%A4%ED%8A%B8%20%EC%B2%98%EB%A6%AC%EC%99%80%20%EC%9B%8C%ED%81%AC%ED%94%8C%EB%A1%9C%EC%9A%B0/14_%EC%A7%80%EC%86%8D%EC%84%B1%20%EC%9B%8C%ED%81%AC%ED%94%8C%EB%A1%9C%EB%A5%BC%20%ED%99%9C%EC%9A%A9%ED%95%9C%20%ED%8A%B8%EB%9E%98%ED%94%BD%20%EA%B8%89%EC%A6%9D%20%EB%8C%80%EC%9D%91.md)
- [다중 브로커 Kafka 클러스터 운영](https://github.com/dnwls16071/backend-engineering-handbook/blob/main/%EC%9D%B8%ED%94%84%EB%9D%BC/kafka/25_%EB%8B%A4%EC%A4%91%20%EB%B8%8C%EB%A1%9C%EC%BB%A4%20Kafka%20%ED%81%B4%EB%9F%AC%EC%8A%A4%ED%84%B0%20%EC%9A%B4%EC%98%81.md)
<!-- RECENT_HANDBOOK_DOCS:END -->

## GitHub Activity

<img src="https://github-stats-extended.vercel.app/api?username=dnwls16071&amp;show_icons=true&amp;include_all_commits=true&amp;rank_icon=github&amp;hide_border=true&amp;theme=react" alt="dnwls16071 GitHub 활동 통계">

## Problem Solving

[![Baekjoon rank on solved.ac](https://mazassumnida.wtf/api/v2/generate_badge?boj=dnwls16071)](https://solved.ac/profile/dnwls16071)

## Contact

- [GitHub](https://github.com/dnwls16071)
- [dnwls16071@gmail.com](mailto:dnwls16071@gmail.com)

# High-Level Design Portfolio

A curated collection of **system design case studies** for real-world applications. Each design document is a comprehensive guide covering requirements, architecture, database schemas, trade-offs, and extensions—perfect for interview preparation and architectural decision-making.

## Purpose

This repository serves as both a learning resource and a portfolio piece, showcasing practical solutions to complex distributed systems challenges. Each design is created with the mindset of a senior engineer, balancing scalability, reliability, and maintainability.

## How to Use

Each design document is **self-contained** and reads like a detailed blog post. Start with the problem statement, understand the requirements, review the architecture diagram, and explore the key trade-offs.

### Structure

- All designs are in Markdown format at the root level
- Each file is independent and can be read in any order
- Diagrams are referenced with draw.io placeholders for easy visualization
- Code examples and database schemas are included where relevant

## Table of Contents

1. **[URL Shortener](#url-shortener)** – Distributed URL shortening service with collision handling and analytics
2. **[LeetCode Platform Design](#leetcode-platform-design)** – Coding platform with distributed execution engine and real-time leaderboard

---

## URL Shortener

A high-level design for a distributed URL shortening service that handles millions of requests with minimal latency and guarantees no collision in generated short codes.

**Key challenges:** Collision handling, distributed ID generation, caching strategy, analytics collection

[→ Read full design](./url-shortener.md)

---

## LeetCode Platform Design

A comprehensive design for a coding challenge platform supporting user authentication, problem submission, distributed code execution, and real-time leaderboards.

**Key challenges:** Sandboxed code execution, consistent ranking, scalability, fault tolerance

[→ Read full design](./leetcode-design.md)

---

## Contributing

Feel free to suggest improvements or additional case studies by opening an issue or pull request.

## License

MIT

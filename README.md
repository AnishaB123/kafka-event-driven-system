# Kafka Event-Driven System

A simple event-driven backend system using Apache Kafka to demonstrate producer-consumer architecture.

## 🚀 Features
- Kafka producer publishes events
- Kafka consumer processes events asynchronously
- Event-driven microservice communication

## 🛠️ Tech Stack
- Java
- Apache Kafka
- Spring Boot

  ## 🏗️ Architecture

Producer service publishes events to Kafka topics.
Consumer service subscribes to topics and processes events asynchronously.

Kafka acts as a message broker to enable loose coupling, scalability, and fault tolerance between services.

## 🔄 Workflow

1. Producer generates events and sends them to a Kafka topic.
2. Kafka broker stores and manages event streams.
3. Consumer listens to the topic and processes messages in real time.
4. System supports asynchronous and scalable event processing.


## 📌 Use Case
Simulates real-time event processing commonly used in distributed systems such as order processing, notifications, and log streaming.

## ▶️ How to Run

1. Start Zookeeper and Kafka broker.
2. Create required Kafka topics.
3. Run the producer application.
4. Run the consumer application to process events.


## 👤 Author
Anisha Reddy Bojja  
MS in Information Systems & Technology  
Backend & Distributed Systems Enthusiast


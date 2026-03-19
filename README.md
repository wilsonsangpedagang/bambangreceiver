# BambangShop Receiver App
Tutorial and Example for Advanced Programming 2024 - Faculty of Computer Science, Universitas Indonesia

---

## About this Project
In this repository, we have provided you a REST (REpresentational State Transfer) API project using Rocket web framework.

This project consists of four modules:
1.  `controller`: this module contains handler functions used to receive request and send responses.
    In Model-View-Controller (MVC) pattern, this is the Controller part.
2.  `model`: this module contains structs that serve as data containers.
    In MVC pattern, this is the Model part.
3.  `service`: this module contains structs with business logic methods.
    In MVC pattern, this is also the Model part.
4.  `repository`: this module contains structs that serve as databases.
    You can use methods of the struct to get list of objects, or operating an object (create, read, update, delete).

This repository provides a Rocket web framework skeleton that you can work with.

As this is an Observer Design Pattern tutorial repository, you need to implement a feature: `Notification`.
This feature will receive notifications of creation, promotion, and deletion of a product, when this receiver instance is subscribed to a certain product type.
The notification will be sent using HTTP POST request, so you need to make the receiver endpoint in this project.

## API Documentations

You can download the Postman Collection JSON here: https://ristek.link/AdvProgWeek7Postman

After you download the Postman Collection, you can try the endpoints inside "BambangShop Receiver" folder.

Postman is an installable client that you can use to test web endpoints using HTTP request.
You can also make automated functional testing scripts for REST API projects using this client.
You can install Postman via this website: https://www.postman.com/downloads/

## How to Run in Development Environment
1.  Set up environment variables first by creating `.env` file.
    Here is the example of `.env` file:
    ```bash
    ROCKET_PORT=8001
    APP_INSTANCE_ROOT_URL=http://localhost:${ROCKET_PORT}
    APP_PUBLISHER_ROOT_URL=http://localhost:8000
    APP_INSTANCE_NAME=Safira Sudrajat
    ```
    Here are the details of each environment variable:
    | variable                | type   | description                                                     |
    |-------------------------|--------|-----------------------------------------------------------------|
    | ROCKET_PORT             | string | Port number that will be listened by this receiver instance.    |
    | APP_INSTANCE_ROOT_URL   | string | URL address where this receiver instance can be accessed.       |
    | APP_PUUBLISHER_ROOT_URL | string | URL address where the publisher instance can be accessed.       |
    | APP_INSTANCE_NAME       | string | Name of this receiver instance, will be shown on notifications. |
2.  Use `cargo run` to run this app.
    (You might want to use `cargo check` if you only need to verify your work without running the app.)
3.  To simulate multiple instances of BambangShop Receiver (as the tutorial mandates you to do so),
    you can open new terminal, then edit `ROCKET_PORT` in `.env` file, then execute another `cargo run`.

    For example, if you want to run 3 (three) instances of BambangShop Receiver at port `8001`, `8002`, and `8003`, you can do these steps:
    -   Edit `ROCKET_PORT` in `.env` to `8001`, then execute `cargo run`.
    -   Open new terminal, edit `ROCKET_PORT` in `.env` to `8002`, then execute `cargo run`.
    -   Open another new terminal, edit `ROCKET_PORT` in `.env` to `8003`, then execute `cargo run`.

## Mandatory Checklists (Subscriber)
-   [ ] Clone https://gitlab.com/ichlaffterlalu/bambangshop-receiver to a new repository.
-   **STAGE 1: Implement models and repositories**
    -   [ ] Commit: `Create Notification model struct.`
    -   [ ] Commit: `Create SubscriberRequest model struct.`
    -   [ ] Commit: `Create Notification database and Notification repository struct skeleton.`
    -   [ ] Commit: `Implement add function in Notification repository.`
    -   [ ] Commit: `Implement list_all_as_string function in Notification repository.`
    -   [ ] Write answers of your learning module's "Reflection Subscriber-1" questions in this README.
-   **STAGE 3: Implement services and controllers**
    -   [ ] Commit: `Create Notification service struct skeleton.`
    -   [ ] Commit: `Implement subscribe function in Notification service.`
    -   [ ] Commit: `Implement subscribe function in Notification controller.`
    -   [ ] Commit: `Implement unsubscribe function in Notification service.`
    -   [ ] Commit: `Implement unsubscribe function in Notification controller.`
    -   [ ] Commit: `Implement receive_notification function in Notification service.`
    -   [ ] Commit: `Implement receive function in Notification controller.`
    -   [ ] Commit: `Implement list_messages function in Notification service.`
    -   [ ] Commit: `Implement list function in Notification controller.`
    -   [ ] Write answers of your learning module's "Reflection Subscriber-2" questions in this README.

## Your Reflections
This is the place for you to write reflections:

### Mandatory (Subscriber) Reflections

#### Reflection Subscriber-1

1. In this tutorial, we used `RwLock<>` to synchronise the use of `Vec` of `Notification`s. `RwLock<>` is necessary because in a multi-threaded web server environment like Rocket, multiple threads may need to access the `NOTIFICATIONS` vector concurrently. `RwLock<>` allows multiple readers to access the data simultaneously, but only one writer at a time. We do not use `Mutex<>` instead because `Mutex<>` only allows one thread to access the data at a time, regardless of whether it is reading or writing. Since reading notifications (e.g., `list_all_as_string`) is more frequent than writing (e.g., `add`), using `RwLock<>` provides better performance by allowing concurrent read access without blocking other readers, while `Mutex<>` would unnecessarily block all other threads even when they only want to read.

2. In this tutorial, we used the `lazy_static` external library to define `Vec` and `DashMap` as a "static" variable. In Rust, static variables must have a value that can be computed at compile time, and Rust enforces strict rules about mutability and thread safety. Unlike Java, where we can freely mutate the content of a static variable via a static function, Rust does not allow mutable static variables to be accessed directly because it could lead to data races in concurrent environments. Rust's ownership and borrowing system enforces memory safety at compile time, so it requires explicit synchronisation mechanisms (like `RwLock<>` or `Mutex<>`) to mutate shared data. The `lazy_static` library allows us to initialise complex static variables at runtime (lazily, on first access) while wrapping them in thread-safe types, thus maintaining Rust's safety guarantees.

#### Reflection Subscriber-2

1. **Have you explored things outside of the steps in the tutorial, for example: `src/lib.rs`?**
   Yes, I briefly looked at `src/lib.rs`. I learned that it is used to define the core module structure and set up shared configurations (like `APP_CONFIG` and the `REQWEST_CLIENT` used for making HTTP requests). It demonstrates how Rocket applications can cleanly separate configuration and shared components from the actual business logic.

2. **Explain how Observer pattern eases you to plug in more subscribers. How about spawning more than one instance of Main app?**
   The Observer pattern makes adding subscribers very easy because the Publisher (Main app) and Subscriber (Receiver app) are loosely coupled. The Publisher only needs a URL to send data to without knowing the Subscriber's internal logic. However, spawning multiple instances of the Main app is harder because each instance would run its own separate memory. We would need a centralized database (rather than in-memory storage like `lazy_static`) so all Main app instances can share the same list of subscribers and products.

3. **Have you tried to make your own Tests, or enhance documentation on your Postman collection?**
   Yes, using Postman is extremely useful. It allows me to manually test endpoints (like `/subscribe` or `/receive`) and instantly see if my JSON payloads and routing are working correctly. It is highly beneficial for both tutorial work and Group Projects to ensure API reliability before integrating it with a frontend.

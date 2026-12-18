# RabbitMQ

1. Producer, queue and consumer: The producer sends messages, the queue stores them, and the consumer processes them.

2. Ready count: Messages accumulated because no worker was available to process them.

3. RabbitMQ Management: Ready decreased and Unacknowledged increased until processing finished.

4. HTTP 202 Accepted: The request was accepted but processing is not guaranteed to finish successfully.

5. Await: Allows FastAPI to handle other work while waiting for RabbitMQ.

6. Prefetch count of 2: The worker could hold two unacknowledged messages but did not necessarily process them simultaneously.

7. Two consumers: Consumers showed 2, with up to 2 unacknowledged messages.

8. Worker stopped: The unacknowledged message was requeued. Duplicate processing can occur if a worker finishes but disconnects before acknowledging.

9. Event loop: It runs other available tasks while waiting for the network operation to finish.


## Lab 8 – Fanout and Topic Routing

1. Shared consumers divide messages, while fanout queues receive separate copies.

2. Analytics accumulated messages while Notification continued processing.

3. order.* matches one additional word. order.# matches zero or more.
   For example, order.created.online only matches order.#.

4. The listener accepts the queue name as an argument.

5. A poison message repeatedly fails processing. Dead lettering
   requires a configured route to redirect failed messages.
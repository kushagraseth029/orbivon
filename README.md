<a href="https://kushagraseth029.github.io/orbivon/"><img src="banner-prahari.jpg" alt="PRAHARI GUARD: an AI that learns what normal looks like, so it can notice danger early" width="100%"></a>

# PRAHARI GUARD

**[Open the website](https://kushagraseth029.github.io/orbivon/)** (English and Hindi, best on a laptop)

When a machine fails slowly, many sensors move a little, but no single one looks wrong. Ordinary alarms can stay silent. PRAHARI GUARD learns what healthy looks like, so it can notice failures nobody has shown it before.

## How it works

```mermaid
flowchart LR
    A["69 sensors"] --> B["Small neural network"]
    B --> C["12 numbers"]
    C --> D["Rebuilds all 69"]
    D --> E["1 score:<br>how far from normal?"]
    E --> F["Alarm, if it stays high"]
```

The network has 7,127 numbers inside it, so it runs in the browser.

## Results in my simulator

| | ORBIVON GUARD | Ordinary alarms |
|---|---|---|
| Failures caught, out of 95 it had never seen | **95** | 73 |
| Time to notice a jammed solar array | **18 minutes** | 148 minutes |

It also gives about one false alarm every 9 hours. I want to bring that down.

## What is real and what is not

- ORBIVON GUARD, for a space station, is a working prototype. The station and its failures are simulated.
- The nuclear plant, aeroplane, submarine, chemical factory, coal mine, oil rig and hospital are ideas. They are not built or trained yet.
- I had the idea, made the design decisions and tested it. AI tools helped me write the code.

## Want to see inside?

The project page is locked with a pass key, and the files here are packed, so you will not find readable code. If you are a judge, a teacher or just curious, write to me: [kushagraseth029@gmail.com](mailto:kushagraseth029@gmail.com)

## Copyright

© 2026 Kushagra Seth. All rights reserved. Please do not copy or reuse this project without my written permission. Open-source software, NASA data and linked reports belong to their owners.

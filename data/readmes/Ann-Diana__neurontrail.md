<p><img src="bilder/logo.svg" alt="NeuronTrail" height="80"></p>

**English** · [Deutsch](README.de.md)

**A hands-on lab where you change a real, trained neural network and see what happens.**

### ▶ Try it: [neurontrail.app/en](https://neurontrail.app/en/)

In your browser, no sign-up and no prior knowledge needed. Works on phones too. Also available in [German](https://neurontrail.app/).

[![Title image: two vehicles with a swinging load on a glowing track](bilder/title-en.png)](https://neurontrail.app/en/)

---

## What it is about

A small neural network drives a vehicle with a swinging load. On the track “Swinging load” the network accelerates too early, and after 0.8 seconds the load tips over.

**Your task:** change a single number in the network so that the load arrives intact in the goal.

Two vehicles drive side by side: blue with the original, gold with your change. After every test, the lab explains in a few steps *why* the drive went the way it did – using the actual numbers from the network.

[![The start view with tasks and track](bilder/start-en.png)](https://neurontrail.app/en/)

## Not a made-up game

Behind the lab is a real network, trained beforehand:

- **7 sensors → 8 neurons → 3 actions** (brake, coast, accelerate)
- **91 learned numbers** – 80 weights and 11 bias values. They decide ten times per second what the vehicle does.
- **1,400 training steps** – the network learned to imitate a rule-based driver. Training took 1.3 seconds.
- **Every test drive is computed afresh.** The server calculates both drives step by step with the network – none of it is a pre-made animation.

In the network you can tap any sensor, neuron or action. A profile then shows what a neuron reacts to, where it stands right now and what it votes for.

![The network with all its connections, next to it the profile and the slider for the selected connection](bilder/network-and-profile-en.png)

## Why did it (not) work?

After every test you see what happened at the top and why underneath – step by step, with the real values from the network. Two charts show the lead of “Accelerate” and the tilt of the load.

![Result of an attempt: “Not yet – but better”, with an explanation in four steps](bilder/attempt-with-explanation-en.png)

## Tasks

1. **Save the load.** Change a single number so that the load arrives. Three tips help if you get stuck.
2. **Does your solution hold?** The same change on four almost identical starts. A solution for just one start is not yet a good solution.

★ **For comparison:** a drive that succeeds from the start.

The “With details” switch also opens a magnifier for individual calculation steps.

## What the lab shows – and what it doesn't

It shows how a single number changes the decisions of a small network, and also where a single number is no longer enough – you will find an example under “Questions about the lab”. It does not show that a network improves itself. The drives are simplified simulations and cannot be transferred to real vehicles.

## Privacy

No sign-up, no tracking, no cookies of its own. Your progress stays in your browser. Details are in the [privacy statement](https://neurontrail.app/en/privacy).

## Feedback

Have an idea, a question or found a bug? Open an [issue](../../issues) here or write to [neurontrail@outlook.de](mailto:neurontrail@outlook.de).

---

© 2026 Annette-D. Majchrowicz · [Legal notice](https://neurontrail.app/en/legal-notice) · [Privacy](https://neurontrail.app/en/privacy)

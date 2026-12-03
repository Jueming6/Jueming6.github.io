---
layout: archive
title: "Safe and resiLient Autonomous decision-Making (SLAM) Lab"
permalink: /research/
author_profile: true
---

The Safe and resiLient Autonomous decision-Making (SLAM) Lab focuses on advancing research in three interrelated areas: 

1. AI-driven UAS autonomy, 
2. Decision-making in multi-agent autonomous systems,
3. Resilient and trustworthy autonomy. 

We integrate artificial intelligence, formal methods, and optimization techniques to enhance the resilience, safety, efficiency, and reliability of cyber-physical systems.

## Resilience

**[UAV trajectory tracking under GPS dropout](https://sajanbhujel.github.io/rl-pwc-flights/)**

When GPS drops out, the onboard position estimate drifts and the flight controller follows that drifted estimate, pulling the vehicle off its planned route. We propose RL-PWC (Reinforcement Learning-Enhanced Predictive Waypoint Compensation), which keeps the existing estimator and controller unchanged and instead shifts the reference waypoints to offset the predicted drift. An LSTM predicts the drift from velocity and angular-rate data, and a reinforcement learning policy decides how much of that prediction to apply, with no additional sensors. The indoor flight test below shows a quadrotor with RL-PWC tracking a square route through a 2-second GPS dropout (shown in red).

<figure style="margin: 0 0 2em 0;">
  <video autoplay muted loop playsinline controls preload="metadata" style="max-width: 100%; height: auto; width: 1000px;">
    <source src="rlpwc_real_flight_gps_status.mp4" type="video/mp4">
  </video>
</figure>

**[UAV GPS spoofing attacks](https://ieeexplore.ieee.org/abstract/document/11032088)**

UAV operational effectiveness heavily depends on the Global Positioning System (GPS), which provides real-time navigation essential for mission success. UAV reliance on GPS introduces potential vulnerabilities to spoofing attacks, where adversaries transmit fictitious signals to disrupt navigation. We propose RLDM-UAV (Reinforcement Learning-driven integrated Detection and Mitigation of UAV GPS spoofing attacks), a novel reinforcement learning framework integrating detection and mitigation to ensure resilient UAV navigation. 

<div style="display: flex; justify-content: left; gap: 20px;">
  <figure style="margin: 0;">
    <img src="spoofing1.png" alt="spoofing1 example" style="max-width: 100%; height: auto; width: 450px;" loading="lazy">
    <!-- <figcaption style="text-align: center;">Figure 1</figcaption> -->
  </figure>
  <figure style="margin: 0;">
    <img src="spoofing2.png" alt="pspoofing2 example" style="max-width: 100%; height: auto; width: 550px;" loading="lazy">
    <!-- <figcaption style="text-align: center;">Figure 2</figcaption> -->
  </figure>
</div>


## Safety

**[Collision Avoidance](https://ieeexplore.ieee.org/abstract/document/9868001)**

To provide safe and efficient computational guidance of operations for unmanned aircraft, we explore the use of a deep reinforcement learning algorithm based on Proximal Policy Optimization (PPO) to guide autonomous UAS to their destinations while avoiding obstacles through continuous control. The proposed scenario state representation and reward function can map the continuous state space to continuous control for both heading angle and speed.


<div style="display: flex; justify-content: left; gap: 20px;">
  <figure style="margin: 0;">
    <img src="ppo1.png" alt="ppo1 example" style="max-width: 100%; height: auto; width: 400px;" loading="lazy">
    <!-- <figcaption style="text-align: center;">Figure 1</figcaption> -->
  </figure>
  <figure style="margin: 0;">
    <img src="ppo2.png" alt="ppo2 example" style="max-width: 100%; height: auto; width: 400px;" loading="lazy">
    <!-- <figcaption style="text-align: center;">Figure 2</figcaption> -->
  </figure>
</div>


**[Safety Bound](https://arc.aiaa.org/doi/full/10.2514/1.I010786)**

A novel method to determine probabilistic operational safety bound for rotary-wing unmanned aircraft systems
(UAS) traffic management is proposed in this work. The key idea is to combine a deterministic model for rotary-wing
UAS flying distance estimation to avoid conflict and a probabilistic uncertainty quantification methodology to
evaluate the risk level (defined as the probability of failure) of separation loss between UAS. The proposed
methodology results in a dynamic and probabilistic airspace reservation to ensure the safety and efficiency of
future UAS operations. The model includes UAS performance, system updating frequency and accuracy, and weather
conditions. Also, the parameterized probabilistic model includes various uncertainties from different sources and
develops an anisotropic operational safety bound.


<div style="display: flex; justify-content: left; gap: 20px; flex-wrap: wrap;">
  <figure style="margin: 0;">
    <img src="bound2.png" alt="bound2" style="width: 350px; height: auto;" loading="lazy">
    <!-- <figcaption style="text-align: center;">Bound 1</figcaption> -->
  </figure>
  <figure style="margin: 0;">
    <img src="bound1.png" alt="bound1" style="width: 250px; height: auto;" loading="lazy">
    <!-- <figcaption style="text-align: center;">Bound 2</figcaption> -->
  </figure>
  <figure style="margin: 0;">
    <img src="bound3.png" alt="bound3" style="width: 320px; height: auto;" loading="lazy">
    <!-- <figcaption style="text-align: center;">Bound 3</figcaption> -->
  </figure>
</div>



## Efficiency 


**[Multi-Agent Cooperative Systems](https://www.sciencedirect.com/science/article/pii/S0925231223010974)**

To learn complex temporally extended tasks, we use a reward machine (RM) to encode each agent’s task and expose reward function internal structures.  We propose a decentralized learning algorithm to tackle computational complexity, called decentralized graph-based reinforcement learning using reward machines (DGRM), that equips each agent with a localized policy, allowing agents to make decisions independently based on the information available to the agents. 

<figure>
  <img src="RGDM.png" alt="cooperative example" style="max-width: 500px; width: 100%;" loading="lazy"/>
  <!-- <figcaption>Figure: Cooperative control in multi-agent UAV swarms.</figcaption> -->
</figure>


**[Multi-Agent Non-Cooperative Systems](https://www.sciencedirect.com/science/article/pii/S092523122400941X)**

We introduce Q-learning with Reward Machines for Stochastic Games (QRM-SG), where RMs are predefined and available to agents. QRM-SG learns each agent’s best-response policy at Nash equilibrium by defining the Q-function in augmented state space that integrates the stochastic game and RM states. The Lemke-Howson method is utilized to compute the best-response policies for the stage game defined by the current Q-functions at each time step. Subsequently, we explore a more challenging scenario where RMs are unavailable and propose Multi-Agent Reinforcement learning with Concurrent High-level knowledge inference (MARCH). MARCH uses automata learning to learn RMs iteratively and combines this process with QRM-SG for learning the best-response policies. 

<div style="display: flex; justify-content: left; gap: 20px;">
  <figure style="margin: 0;">
    <img src="noncoop.png" alt="noncoop1" style="max-width: 110%; height: auto; width: 250px;" loading="lazy">
    <!-- <figcaption style="text-align: center;">Figure 1</figcaption> -->
  </figure>
  <figure style="margin: 0;">
    <img src="QRMSGflowchart.png" alt="noncoop2 example" style="max-width: 80%; height: auto; width: 750px;" loading="lazy">
    <!-- <figcaption style="text-align: center;">Figure 2</figcaption> -->
  </figure>
</div>

<!-- 

<figure>
  <img src="QRMSGflowchart.pdf" alt="Non-cooperative example" style="max-width: 800px; width: 100%;"/>
  <!-- <figcaption>Figure: Cooperative control in multi-agent UAV swarms.</figcaption> -->
<!-- </figure> --> 






## Reliability

**[Maintenance Scheduling](https://www.sciencedirect.com/science/article/pii/S0952197621004565)**

A generic model for maintenance scheduling is introduced, in which the maintenance planning is formulated as a Markov Decision Process (MDP) problem and linear optimization problem. A novel Linear Programming enhanced RollouT (LPRT) method is proposed, which is based on linear programming (LP) and rollout. LPRT combines the advantages of two methods and is well-suited to deal with the maintenance scheduling problem with an infinite horizon and stochastic uncertainties. The proposed method is applied to both the deterministic case and the stochastic case.


<figure>
  <img src="LPRT.jpg" alt="lprt example" style="max-width: 500px; width: 100%;" loading="lazy"/>
  <!-- <figcaption>Figure: Cooperative control in multi-agent UAV swarms.</figcaption> -->
</figure>

**[Integrated Production and Maintenance Scheduling](https://www.sciencedirect.com/science/article/pii/S0360835223006551)**

We propose a novel method called Knowledge Enhanced Reinforcement Learning (KERL), which adopts a centralized multi-agent actor-critic architecture. KERL enhances the performance of Reinforcement Learning (RL) for multi-machine production and maintenance scheduling by leveraging the prior knowledge of the constraint to determine the production decisions and handle the cooperation among machines in the system.

<figure>
  <img src="KERL.png" alt="kerl example" style="max-width: 600px; width: 80%;" loading="lazy"/>
  <!-- <figcaption>Figure: Cooperative control in multi-agent UAV swarms.</figcaption> -->
</figure>
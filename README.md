# Cost-Flow

### Inference-Time Cost Guidance of Flow-Matching Policies for Robot Navigation and Manipulation

**Venkata Sai Deepak Mutta and Dr.Soroush Korivand**  
Michael W. Hall School of Mechanical Engineering, Mississippi State University

## Overview

Cost-Flow is an inference-time guidance framework that steers frozen flow-matching policies using explicit, editable costs on the predicted consequences of robot actions. Rather than retraining the policy or relying on a learned value critic, Cost-Flow incorporates deployment-time requirements directly into the action-generation process while retaining the learned imitation policy as an action prior.

## Project Demonstration

The following video showcases Cost-Flow in simulated mobile robot navigation and robotic manipulation tasks.

https://github.com/user-attachments/assets/432af408-26f4-41c9-b7d0-8d752bf93dcf

## Main Contributions

- **Inference-time cost guidance:** A unified guidance rule that evaluates one-step endpoint estimates of action chunks and applies cost-gradient corrections during the later stages of flow integration, without retraining the policy or backpropagating through the policy network.
- **Task-specific consequence modeling:** A learned dynamics model for mobile robot navigation, and a calibrated joint-response rollout model combined with forward kinematics and geometric collision-clearance costs for robotic manipulation. Explicit costs guide goal reaching, obstacle avoidance, action-bound compliance, and unsafe-contact avoidance as appropriate to each task.
- **Evaluation across two robotic embodiments:** A paired simulation study comparing Cost-Flow against nominal flow matching and critic-guided baselines on a Leatherback wheeled robot across four obstacle layouts and an SO-101 robotic arm performing shelf-to-bin manipulation.

## Key Highlights

- **Robot navigation:** Improved goal-reaching performance and obstacle avoidance across changed obstacle layouts without retraining the policy.
- **Robot manipulation:** Reduced unsafe-contact duration and realized safety cost while maintaining comparable overall task success.
- **Deployment-time flexibility:** Explicit, editable task costs allow the same guidance framework to accommodate different robotic tasks and deployment requirements.

## Code Availability

**Code coming soon!**

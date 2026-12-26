# MES Developer Course Ignition Add-on

Connects the packaging line in the MES Developer Course app to Ignition. Machine states, counts and faults reach the manufacturing execution system (MES) through Ignition, and orders and andon light colors go back to the machines. The MES itself doesn't change.

It is the package for part 2, modules 11 and 12, of the course **Connect Ignition to Fuuz** in the Fuuz LMS.

## What's inside

| Flow | What it does |
|---|---|
| **Ignition 01 - Standard Signals From Ignition** | Sends states, counts and faults to the MES. Installs switched off |
| **Ignition 02 - Order Download Through Ignition** | Writes a loaded order to the machine's tags |
| **Ignition 03 - Andon Light Through Ignition** | Sets the machine's stack light |

[subscriptions.graphql](https://github.com/Fuuz-Deployment/mes-developer-course-ignition-add-on/blob/main/subscriptions.graphql) creates the 27 tag subscriptions that Ignition 01 needs.

## Requirements

- A Fuuz app with the finished MES Developer Course, on Fuuz 2026.12 or later. Either you built it in that course's labs, or you install its packages in a new, empty app, in this order: `MES Developer Course` (also on the Fuuz Marketplace), `MES Developer Course Solution`, `MES Developer Course Andon Add-on`. The [MES course's setup guide](https://github.com/Fuuz-Deployment/fuuz-mes-developer-course/blob/main/GETTING-STARTED.md) shows how, in steps 1 to 3 and 7.
- Ignition 8.3 or later, with the Fuuz module. Get the module at [Fuuz and Ignition](https://www.fuuz.com/platform/ignition).
- A Fuuz Device Gateway with the Ignition driver.
- The line's tags and Perspective project, from the folder `part-2` of the [course files zip](https://github.com/Fuuz-Deployment/connect-ignition-to-fuuz/releases/latest/download/connect-ignition-to-fuuz-course-files.zip).
- Fuuz Kojo, which supplies the simulated machines. It is part of the Factory Simulation Suite on the Fuuz Marketplace.

Use a training or sandbox application.

## Install

Modules 11 and 12 walk you through every step. In short:

1. Install this package in the MES Developer Course app.
2. In `subscriptions.graphql`, replace `YOUR_GATEWAY_DEVICE_ID` and `YOUR_GATEWAY_ID` with your own ids. Run it once in the API Explorer.
3. Open **Ignition 01** in the flow designer. In each Device Subscription node, select the subscription its note names. Save and deploy.
4. Switch off the course's **Edge 01**, **Edge 02** and **Edge 03**, then switch on **Ignition 01**. Only one route may be on at a time.
5. For orders and andon lights, follow module 12.

To go back, switch off Ignition 01, then switch on Edge 01, 02 and 03.

## Upgrade

A newer package replaces the flows. Select the subscriptions again (step 3), then check that Ignition 01 is switched on.

## Support

Questions go to the Fuuz Community, or to sales@fuuz.com.

Ignition is a trademark of Inductive Automation. This add-on is made by Fuuz.

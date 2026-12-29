# MES Developer Course Ignition Add-on

Connects the packaging line in the MES Developer Course app to Ignition. Machine states, counts and faults reach the manufacturing execution system (MES) through Ignition, and orders and andon light colors go back to the machines. Seven Fuuz screens show the line live from Ignition's tags. The MES itself doesn't change.

It is the package for part 2, modules 11 and 12, of the course **Connect Ignition to Fuuz** in the Fuuz LMS.

## What's inside

| Flow | What it does |
|---|---|
| **Ignition 01 - Standard Signals From Ignition** | Sends states, counts and faults to the MES. Installs switched off |
| **Ignition 02 - Order Download Through Ignition** | Writes a loaded order to the machine's tags |
| **Ignition 03 - Andon Light Through Ignition** | Sets the machine's stack light |
| **Ignition 04 - Live Line 1 Values** | Sends each tag change to the open Fuuz screens |
| **Ignition 05 - Read Line 1 Once** | Reads every value once when a Fuuz screen opens |
| **Ignition 06 - Send To A Machine Screen** | Writes a speed target and a message to Ignition |
| **Ignition 07 - Shift So Far** | Works out the current shift for the Shift screen |

| Screen | What it shows |
|---|---|
| **Line 1 Overview** | All four machines, and the active alarms |
| **Line 1 Machine** | One machine in detail, and a form that sends a speed target and a message to its operator |
| **Line 1 Alarms** | What needs attention now, and why each machine last stopped |
| **Line 1 Shift** | The current shift so far, from the MES |
| **Line 1 Work Orders** | What runs, what comes next, and the order each machine received |
| **Line 1 Call For Help** | Calls for help, with the stack lights |
| **Ignition Connection** | Whether values arrive, and what Ignition and the MES each know |

[subscriptions.graphql](https://github.com/Fuuz-Deployment/mes-developer-course-ignition-add-on/blob/main/subscriptions.graphql) creates the 27 tag subscriptions that Ignition 01 needs. [screen-subscriptions.graphql](https://github.com/Fuuz-Deployment/mes-developer-course-ignition-add-on/blob/main/screen-subscriptions.graphql) creates 33 more for the screens.

## Requirements

- MES Developer Course 1.18.0 or later.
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
6. For the screens, replace `YOUR_GATEWAY_DEVICE_ID` in `screen-subscriptions.graphql` and run it once. Open **Ignition 04** in the flow designer. In the node **Line 1 Tags**, choose your Ignition device and your gateway, and leave **Device Subscription** at `#`. Save and deploy. The screens need the device links from module 12, part 1.

To go back, switch off Ignition 01, then switch on Edge 01, 02 and 03.

## Upgrade

A newer package replaces the flows. From 1.1.0 to 1.2.0:

1. Import the newer `line1-tags.json` in Ignition with **Collision Policy** at **Overwrite**, and import `line1-project.zip` again.
2. On the **Versions** tab of **Ignition 01**, deploy the version in which you selected the subscriptions. It works the same as the new one. Check that Ignition 01 is switched on.
3. Do step 6 above.

## Support

Questions go to the Fuuz Community, or to sales@fuuz.com.

Ignition is a trademark of Inductive Automation. This add-on is made by Fuuz.

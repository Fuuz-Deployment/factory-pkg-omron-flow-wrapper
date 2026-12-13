# Factory Sim Omron Flow Wrapper Package

**Part 2 of 2: the Fuuz package.** It installs into your Fuuz tenant and connects it to the **Omron NX / NJ / CP2E (OPC UA + Modbus TCP)**
simulator (`omron-nx`), which is [Part 1, Factory Sim Omron Flow Wrapper](https://marketplace.fuuz.com/apps/factory-sim-omron-flow-wrapper) and runs in Docker on your own computer.

An Omron NX / NJ / CP2E flow wrapper cell with checkweigher and reject gate (OPC UA + Modbus TCP). Packaging machine data from Omron controllers.

The package adds 3 devices, 7 device subscriptions, 3 data flows and 1 screen to your tenant, bound to the device gateway the
[Factory Simulation Suite](https://marketplace.fuuz.com/apps/factory-simulation-suite) installs and pairs as `sims-gateway`.

## Install

1. Install the Factory Simulation Suite once ([how](https://github.com/Fuuz-Deployment/factory-simulation-suite#install)): its installer for Windows, macOS or Linux sets up
   Docker, the launch panel and the shared Fuuz device gateway.
2. Install the simulator, [Factory Sim Omron Flow Wrapper](https://marketplace.fuuz.com/apps/factory-sim-omron-flow-wrapper): in the launch panel at http://localhost:7990 click
   **Install** on it, or pick it in the installer's list.
3. Pair the gateway once: open http://localhost:5990, sign in with your Fuuz email, password and domain, pick your
   tenant, keep the suggested gateway user email and click **Create/Log in user**. It pairs as `sims-gateway`.
4. Install this package into the same tenant from the Fuuz Marketplace, or import
   [Plant Sim Omron Flow Wrapper@1.0.1.fuuz](Plant%20Sim%20Omron%20Flow%20Wrapper@1.0.1.fuuz) from this repo.
5. Give yourself the **Plant Simulators** role, then open **Omron Flow Wrapper Dashboard**. The simulator's own page (from the launch panel) walks
   through the same steps under **Connect to Fuuz**.

## What's inside

- Devices: simsOmronNx102Modbus, simsOmronNx102Opcua, simsOmronCp2eModbus
- Screens: Plant Sim Omron Flow Wrapper Dashboard
- Routes: Omron Flow Wrapper Dashboard
- Data flows: simsDeviceDashboard, simsNativeSeed, simsOmronNx102ModbusLive
- Roles: Plant Simulators
- Device subscriptions: 7

Version 1.0.1. Built in [fuuz-plant-sim](https://github.com/Fuuz-Deployment/fuuz-plant-sim). For development, demos
and training, not for production use.

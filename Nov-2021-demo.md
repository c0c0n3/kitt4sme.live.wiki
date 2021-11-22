> jotting down a rough storyline... 


### Purpose
* Demo basic Diagnose/Compose flow.
* Demo basic Sense/Intervene flow.

### Lay of the land
* CSIC lab = shop floor
* VTT servers host the live KITT4SME platform
* RAMP cloud lets user log in and trigger kit deployment
* RAMP hosts dashboards sourcing data from KITT4SME
* KITT4SME kit = CSIC AI service + (RAMP) dashboard
* KITT4SME live platform hosts infra to deploy & run the AI, connect
  it to the shop floor, store time series, etc.

### Limitations
* Platform still under heavy development, some components can't be
  deployed yet---e.g. Adaptive Q, Configurator.
* RAMP integration still ongoing, some demo steps will be manual.

### Diagnose/Compose
Explain the ideal flow should be similar to steps (1) to (7) from:

* https://github.com/c0c0n3/kitt4sme/wiki/Diagnose,-compose,-and-RAMP

Stress this is a work in progress, we're busy developing Adaptive Q
& Configurator as well as RAMP integration. Still, we're able to give
you a sneak preview of the Diagnose/Compose flow: 

1. Factory owner logs onto RAMP
2. Factory owner interacts w/ RAMP questionnaire page to figure out
   what kit to deploy---outcome: CSIC kit
3. Factory owner presses the CSIC kit deploy button---also show kit
   in RAMP registry
4. Manual step: enable K8s manifest in kitt4sme repo
5. KITT4SME detects the new kit and deploys it---show this as it
   happens in the Argo CD UI
6. Later on, the factory owner navigates to CSIC dashboard to see live
   data coming in as well as roughness prediction---see Sense/Intervene
   below.

### Sense/Intervene
1. Turn on machine at CSIC lab
2. KITT4SME receives data and platform services process it---show
   this as it happens in the mesh control UI (Kiali)
3. Explain quickly what's happening under the bonnet:
     1. CSIC agent POSTs data D
     2. Orion receives D
     3. Orion sends D to CSIC (trained) ML service M
     4. M estimates roughness average Ra
     5. M writes Ra back to Orion
     6. Orion sends Ra to QuantumLeap
     7. QuantumLeap builds the time series Ra(t)

   Use Kiali's service graph to show the live flow and avoid tech
   jargon (e.g. "POSTs");
   also introduce each component w/ a snappy one-liner, e.g. Orion
   keeps track of and manages the shop floor's current IoT state.
4. Mention tracing & security; can't show here b/c we need to keep
   the demo short, but reviewers can, in their own time, have a look
   at the old demo cluster over here:
   https://github.com/c0c0n3/kitt4sme/blob/master/poc/
5. Factory owner logs into RAMP and navigates to CSIC dashboard
6. Dashboard plots Ra(t)

### Slides
Introduce the stuff you'll be demoing w/ a couple of slides
* purpose & goal
* lay of the land---component and responsibilities, see above
* data flow

Then we should probably have a slide after the live demo to sum up
why what we've built is valuable and how it's in line w/ project
objectives.

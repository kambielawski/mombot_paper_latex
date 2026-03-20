# Robot Scientist

## Abstract

Here we present a scalable laboratory platform that integrates hardware capable of executing several modalities of physical interventions and can be autonomously controlled by artificial intelligence. This "robot scientist" automatically proposes new experiments, executes them, and uses data from previous and ongoing experiments to inform the choice of the next experiment. Over several iterations of automated experimentation, an active learning algorithm makes more intelligent choices about which experiment would be most informative to run next. We perform several manual experiments on diverse biological materials derived from *Xenopus* to demonstrate the basic hardware capabilities, including the control of electric fields, mechanical vibration modulation, temperature modulation, and semi-automatic chemical delivery. Finally, we present an active learning algorithm which we use to propose and execute a sequence of automated experiments to show for the first time a closed-loop robot scientist in the field of synthetic developmental biology.

## Introduction and Background

Artificially intelligent robotic experimentation systems have become prominent characters in scientific laboratories across the planet over the past two decades. In 2004, the robot scientist Adam entered the field of chemistry, carrying out experiments at a rate far exceeding human scientists. Many automated and intelligent chemical experimentation systems have been introduced since then. In materials science, intelligent robotic probing systems have automatically searched for novel materials by synthesizing and characterizing materials iteratively. In physics, online machine learning processes discovered novel emergent physical properties in complex materials. Most relevantly, in synthetic biology, automated experimentation systems have been used to optimize cell culture media and protocols, train and characterize the behavior of model organisms, perform and characterize tissue scratch assays and design polymer-protein hybrids. Here, we close the automatic experimentation loop in the field of synthetic developmental biology by introducing a new integrated hardware system controlled by an online artificial intelligence platform which implements active learning algorithms to choose optimal experiments given different research objectives. We present for the first time a multiplexed lab robot which can programmatically apply and modulate four types of physical stimulus to biological material within a 4.xcm petri dish: thermal, electrical, mechanical, and chemical. Additionally, a high-resolution imaging system is on board to observe experimental results.

We experiment on three distinct forms of biological material from the Xenopus Laevis frog species: full Xenopus embryos, disaggregated embryonic deep ectodermal cells, and motile mucociliary organoids formed from stage 9 Xenopus animal caps (colloquially termed "xenobots"). <explanations/references to why each of these physical stimuli might be biologically relevant to xenopus development>. The field of biological robotics harnesses native biochemical, biomechanical, and bioelectrical functions of living cells and deploys them towards novel bioengineering goals. In contrast to the reductionist approach of classical developmental biology which seeks to reveal genes, molecular networks, organizing centers, etc. which drive metazoan development, biorobotics utilizes an ab initio behavioral approach which enables the study of basic biological phenomena like self-organizing dynamics, intrinsic self-repair mechanisms, and novel morphologies.

The most obvious benefits to imbuing experimental workflows with artificial intelligence are in post-experiment data analysis and model creation—less obviously, AI can meaningfully participate in the experimental design process using active learning techniques (Seung 1992; Jones 1998; Settles 2009; Shahriari 2016). Broadly, active learning techniques transcend simple parameter fitting by intelligently curating information-dense datasets using relatively few samples, which is extremely important when data is expensive to procure and experiments are laborious to run. The active learner we deploy here is a minimal proof-of-principle design, which seeks to execute experiments predicted to be maximally informative. <unique challenges for active learning: re-labeling (same intervention, different outcomes), noise, >

The experiments we present here demonstrate the basic capabilities of the integrated system. First, we manually modulate temperature for several batches of wild-type Xenopus embryos to demonstrate the ability to speed and slow embryonic development, as previously reported in the literature (). Next, we load seven batches of disaggregated early-stage epithelial cells taken from Xenopus animal caps to demonstrate the cell-level resolution of the cameras above each of the system's wells. Finally, to demonstrate both the electric field control capability and the fully integrated robot scientist system, we allow the active learning algorithm to control the hardware to search a limited space to learn what time durations of high-current electrical stimulus produce uncertain experimental outcomes, as a simple "hello world" research agenda.

## Results

In this section we report four experiments to demonstrate the hardware capabilities and proof-of-principle active learner for autonomous experimentation. First, we demonstrate the ability to speed and slow Xenopus embryonic development using the system's temperature modulation ability. Second, we demonstrate the vibrational capabilities by automatically and mechanically pushing deep ectodermal cells into dense clusters which later aggregate into spheroids and even later become motile, demonstrating for the first time an autonomous manufacturing method for motile organoids. In the same experiment we highlight the single-cell resolution of the system's imaging hardware. Third, we demonstrate the system's chemical delivery mechanism by semi-automatically delivering hydrogen peroxide to xenobots and report a temporary decrease in movement. Fourth and finally, we allow an active learning algorithm to automatically carry out experiments on single xenobots in a "hello, world" research agenda. As a proof-of-principle that AI-guided experimentation can result in more efficient experimentation than randomly carrying out experiments, we show that our active learning algorithm proposes experiments nearer to the point of highest uncertainty than would randomly sampling the experiment search space.

### Hardware Validation

#### Automated vibrational assembly of organoids

To demonstrate the imaging capabilities of the system, we manually loaded a high density of disaggregated deep ectodermal cells from *Xenopus* animal caps into a single well. The system's cameras resolve individual cells (Figure 3a–c), enabling segmentation and tracking of cell aggregation dynamics. Over the course of 8 hours, cells self-organized into aggregates of increasing size (Figure 3d–e).

To demonstrate the vibrational capabilities, we loaded two additional batches of loose cells, each initialized in a scattered, uniformly distributed arrangement. One well served as an untreated control, while the other received several iterations of vibrational stimulus at various frequencies (see Supplemental Materials for vibration parameters). The control well remained scattered over the observation period, while in the vibration-treated well, cells were mechanically pushed into denser clusters, producing a distribution of aggregate sizes (measured in pixels²) shifted toward larger aggregates compared to the control (Figure 3f). Approximately 48 hours after vibrational treatment, the aggregates in the treated well had formed organoids that became spontaneously motile (Figure 3g), demonstrating for the first time a fully automated method for manufacturing motile organoids from loose cells.

#### Chemical delivery

To validate the chemical delivery system, we semi-automatically delivered hydrogen peroxide at two concentrations (LOW_CONC and HIGH_CONC) to motile organoids (n=3 per concentration) and tracked their velocity over time (Figure 4). Organoids exposed to the low concentration showed no appreciable change in velocity relative to baseline. Organoids exposed to the high concentration exhibited a marked decrease in velocity and did not recover over the observation period. We note the small sample size (n=3 per condition); these results serve as a proof-of-principle demonstration of the chemical delivery hardware rather than a definitive characterization of dose-response.

#### Temperature Modulation

To demonstrate the temperature control capabilities of the system, we loaded individual wild-type *Xenopus* embryos (n=1 per condition) into wells held at 14°C, 16°C, 18°C, 20°C, and 22°C, and tracked their developmental progression using Nieuwkoop-Faber (NF) staging over time (Figure 5). Embryos at higher temperatures developed faster, reaching later NF stages earlier than those at lower temperatures, consistent with the well-established relationship between temperature and developmental rate in *Xenopus*. These results confirm that MOMbot's thermal modulation system can reliably speed and slow embryonic development across the accessible temperature range.

### Autonomous Experimentation

## Discussion

## Methods

### Hardware System Architecture

The integrated robotic system takes up a 6ft by 6ft footprint in the lab space. Mombot's primary workspace is encased by glass, with two doors that remain locked during the system's usage. The encasing is to protect lab technicians from the high-velocity gantry system. Mombot's workspace contains 5 "stations" (each with 2 experiment wells), a pipette tip dispenser, a liquid reservoir, and a pipette tip discard bin. A chiller unit, a housing unit for electrical wiring, and a housing unit for compute and networking are all stored underneath Mombot's primary workspace. On the front of Mombot is a user interface panel with 4 buttons, a hardware override switch which forces the doors to be open-able and the gantry to shut off, and a toggle switch for resetting the system with a power cycle. The Start button starts the system, the Emergency Stop button cuts power to the system's hardware, and the Service button unlocks Mombot's doors to allow an operator access to the workspace.

### One station

A single Mombot station is an integrated unit consisting of two independent experimental wells. Each station can modulate a single temperature and vibration value for both of its wells. Otherwise, each well can independently receive liquid delivery and control electrical stimulus. Each station has a lid containing ambient LED lighting and two cameras, one positioned above each of the two wells. The station lid contains a Raspberry Pi 5 (RPi5) computer and a custom PCB to network the RPi5, the two cameras, and the ambient LEDs. The bottom of the station contains a voice coil (to provide vibrational stimulus), a thermal plate connected to the system's chiller, a custom PCB to facilitate the electrical stimulus, and a Raspberry Pi Zero (RPi0) computer to control each of these hardware components. The RPi0 and the RPi5 are connected through a physical UART backchannel, and both are networked to an aggregate network switchboard which connects to the Mombot Core PC.

### Sensors and Actuators

#### Imaging

64MP Hawkeye Arducam
0.5x focal reducer
Each station lid on Mombot consists of two high-resolution (64MP Hawkeye Arducam) cameras which image both wells on the station. The cameras are embedded in a custom PCB within the station's lid. The cameras sit 5.2 centimeters above the temperature plate, with an Alstar 0.5x focal reducer sitting <> centimeters in front of the camera. LEDs inside the lid casing illuminate the wells during imaging through a white acetal sheet diffuser.

#### Chemical delivery system

Zaber Gantry system
Hamilton Zeus-X1 pipette
The chemical delivery system consists of two coupled components: a Zaber LC40 dual motor gantry system and a Hamilton pipetting system. The gantry system can move in the XYZ plane, and the pipette system can move the pipette in the Z axis. When the AI sends a command for a chemical stimulus to be delivered to one of the wells, the wet lab workflow is the following: 1) an indicator light on the system's light tower indicates a service is needed, and the relevant station's lid indicates it needs to be removed, 2) an operator opens the system's doors, removes the lid (imaging is paused during this period), closes the doors, presses start, 3) the chemical is dispensed with the pipetting system, and finally 4) operator opens the doors, replaces the lid, closes the door, and presses start to continue the system's "normal" operation.

#### Vibration

Controllable voice coil
Each station modulates a vibration stimulus using a Linear Voice Coil Motor actuator (LVCM) sourced from Moticont. The voice coil is controlled with software through the bottom PCB. The vibrations are localized to each station by four dampener springs.

#### Temperature

A Thermorack 800 chiller unit is housed underneath Mombot's primary workspace. Tubing is run from the chiller and through each station's cold plate. One coolant line is used for the entire system, and each station's temperature is modulated independently by a thermoelectric cooler (TEC), which is controlled by the bottom PCB. The TEC sits between a heat sink (which coolant runs through) and the aluminum plate which petri dishes are loaded onto. The range of temperatures accessible is between 1C and 30C with a step size of 1C.

#### Electrical fields

A custom removable electrode ring contains eight iridium-coated titanium electrodes lining the circumference. The electrode rings slots into a pogo pin port on a custom PCB breakout board. In the bottom stim apparatus, an RPi0 connects to a more extensive custom PCB which houses the electrical components for modulating each electrode pair independently. The RPi0 houses driver software for the electrode ring. The software can control the direction and the strength of the electric field generated. The field strength ranges between 0 and 20 milliamperes, and the direction of the current ranges between 0 and 360 degrees, at 15 degree increments.

### Software System Architecture

A collection of software components controls Mombot to optimize a human-specified objective function. The core intelligence consists of a variance-driven active learning algorithm that selects experiments for new batches, where "batch" refers to all biological material in a single Mombot well. Architecturally, parallel "babysitter" processes manage the lifecycle of every active batch. When a new intervention is required, the babysitter spawns an inverse process that reads the current pre-intervention velocity from disk, queries the active learning algorithm, and writes a structured intervention file that the babysitter then executes on the hardware.

#### Observation Space and Search Space

Mombot's primary sensors are high-resolution cameras streaming 9152×6944 RGB images (~168.7M float values) every 5 seconds per active batch. These high-dimensional observations are compressed via computer vision preprocessing to a single scalar: the motile organoid's velocity. The relevant observational variables are v_pre (pre-intervention organoid velocity) and v_post (post-intervention organoid velocity).

The full theoretical experiment search space spans multiple physical modalities and parameters. We reduced this to a single modality (DC electrical fields at fixed current of 20 mA and fixed angle of 270°) and a single free parameter: the duration d of the electrical intervention. The search space is discretized as d ∈ {0, 1000, 2000, …, 300,000} ms (i.e., 0 to 300 seconds in 1-second increments), yielding 300 candidate interventions per selection step.

#### Predictive Regression Model

We use a polynomial regression model to predict post-intervention velocity from pre-intervention velocity and intervention duration. The raw input vector x = [v_pre, d] is augmented with nonlinear features to form:

x' = [v_pre, d, v_pre², d², v_pre · d]

The augmented features are standardized (zero mean, unit variance) using a standard scaler fitted on the training data. We then fit an ordinary least squares (OLS) linear regression on the standardized features:

v̂_post = β₀ + β₁ṽ_pre + β₂d̃ + β₃ṽ_pre² + β₄d̃² + β₅(v_pre · d)~

where tildes denote standardized features. This formulation captures quadratic effects of both input variables and their first-order interaction, while remaining computationally inexpensive to fit as the training set grows incrementally.

#### K-Nearest Neighbor Variance Model

To estimate local outcome uncertainty, we employ a two-stage heteroscedastic variance model. First, residuals are computed from the mean model's training-set predictions:

rᵢ = v_post,i − v̂_post,i

The squared residuals rᵢ² serve as pointwise variance estimates. A K-nearest neighbors (KNN) regressor (K = 5, distance-weighted) is then fitted to predict rᵢ² from the raw (non-augmented) input x = [v_pre, d], separately standardized. For a new query point x*, the variance estimate is:

Var̂(v_post | x*) = KNN₅(x*)

where KNN₅ returns the distance-weighted average of the five nearest squared residuals. The number of neighbors is clamped to min(K, n−1) where n is the current training set size, ensuring the model remains valid in early iterations. Notably, the variance model operates on the raw two-dimensional input space rather than the augmented feature space, so that the KNN distance metric reflects proximity in the physically interpretable (v_pre, d) plane.

#### Active Learning Acquisition Function

The active learner selects the next experiment by maximizing an upper confidence bound (UCB) acquisition function that balances variance exploitation with density-based exploration. For a given observed v_pre, each candidate duration d_c is scored as follows.

First, the predicted variance σ̂²(d_c) is obtained from the KNN variance model. Second, a density-based exploration bonus is computed:

ρ(d_c) = 1 / (|{i : |dᵢ − d_c| < h}| + 1)

where h is a bandwidth parameter (default 50,000 ms) and the count runs over training-set durations dᵢ. This term is large in regions of the duration axis that are sparsely sampled, providing an additional exploration incentive beyond the variance signal.

Both terms are normalized to [0, 1] by dividing by their respective maxima across the candidate set, then combined:

a(d_c) = σ̂²(d_c) / max_d' σ̂²(d') + β · ρ(d_c) / max_d' ρ(d')

where β (default 0.5) controls the exploration–exploitation tradeoff. The selected intervention is d* = argmax_d_c a(d_c).

This acquisition function preferentially samples high-uncertainty regions of the experimental space while also encouraging coverage of unexplored duration ranges, even when the variance model has not yet learned to assign high uncertainty to those regions.

#### Intervention Execution

Once the active learner selects a duration d*, an intervention is constructed specifying a DC electrical stimulation at 20 mA, 270° angle, 0 Hz frequency (DC only), and the selected duration. The intervention is serialized as a JSON command model and written to the batch's intervention directory, where the babysitter process detects it and dispatches it to the hardware. After the intervention and a post-observation period, the resulting v_post is recorded and appended to the training set for subsequent iterations.

### Wet Lab Protocols

#### Embryo Preparation

#### Organoid generation

#### Loose cell protocol

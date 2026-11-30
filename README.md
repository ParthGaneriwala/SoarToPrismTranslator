# Soar to PRISM Translator: Multiagent PTA

<p align="center">
  <img src="soar-prism-logo.png" alt="Soar to PRISM Translator logo" width="520">
</p>

This branch translates multiagent models written in the [Soar cognitive architecture](https://soar.eecs.umich.edu/) into probabilistic timed automata (PTAs) for the [PRISM model checker](https://www.prismmodelchecker.org/). Each Soar agent becomes one PRISM module, and the signals that agents exchange through input and output links become synchronized actions.

Other branches of this repository:
- `main` / `dtmc`: single agent Soar to DTMC translation (NASA Formal Methods 2026).
- `pta-translation`: single agent Soar to PTA translation (work in progress).

**Paper:** Translating Multiagent Soar Models into Probabilistic Timed Automata for Verification in PRISM (link to be added).

---

## What the translator does

For each Soar agent, the translator builds a PTA tuple from the agent's productions:
- **Clocks:** timing counters that apply productions increment and that conditions compare with a symbolic bound, such as a delay or a deadline.
- **Locations:** working memory variables that conditions test and apply productions update.
- **Actions:** one per apply production. Signals sent or received through the input and output links share one label, so sender and receiver synchronize.
- **Edges:** guards from the clock conditions, and probabilistic outcomes from numeric operator preferences.
- **Invariants:** upper bounds on clocks, so time cannot pass a delay or a deadline.

Input values that no agent writes (delays, deadlines, accuracies) become PRISM constants, so one generated model covers every setting.

---

## Project Structure

```bash
SoarToPrismTranslator/  (branch multiagent-pta)
├── src/
│   └── main/
│       ├── antlr4/
│       │   └── edu/fit/assist/soar/
│       │       └── Soar.g4                    # ANTLR4 grammar for parsing Soar rules
│       └── java/
│           └── edu/fit/assist/translator/
│               ├── soar/
│               │   ├── main.java              # Entry point for the translation tool
│               │   ├── MultiPtaLoader.java    # Finds the agents declared in load.soar and loads each with JSoar
│               │   ├── MultiPtaVisitor.java   # Parses the productions of one agent
│               │   ├── MultiPtaExtractor.java # Constructs the PTA tuple of one agent
│               │   ├── MultiPtaModel.java     # PTA tuple of one agent
│               │   ├── MultiPtaEmitter.java   # Writes all agents as one PRISM PTA model
│               │   └── ...
│               └── gen/                       # Generated ANTLR parsers
├── models/
│   ├── railroad-crossing/                     # Train, Controller, Gate; delays are PRISM constants
│   ├── railroad-crossing-fixed-delays/        # Same agents with fixed delays
│   └── attention/                             # Attention at a Security Checkpoint (Environment, Scenario, Mission)
├── simulations/
│   ├── railroad-crossing/                     # Soar sweep over both delays (safe or unsafe)
│   └── attention/                             # Soar Monte Carlo estimate of the tagging probability
├── README.md
└── pom.xml                                    # Maven build file
```

Each model folder holds the Soar agents (one subfolder per agent), the top level `load.soar` that declares them, the generated PRISM model `<folder>_translated.pm`, and a PRISM properties file `<folder>.props`.

---

## Requirements

- Java 17+
- [Apache Maven](https://maven.apache.org/) (for building the project)
- [PRISM](https://www.prismmodelchecker.org/) 4.8 or later (for checking the generated models)
- Python 3.12 and a Soar install, only for the scripts in `simulations/`

---

## Getting Started

### 1. Clone the branch

```bash
git clone -b multiagent-pta https://github.com/ParthGaneriwala/SoarToPrismTranslator.git
cd SoarToPrismTranslator
```

### 2. Build the project

```bash
mvn clean compile
```

### 3. Run the translator

Pass the top level `load.soar` of a multiagent model:

```bash
mvn exec:java -Dexec.args="models/railroad-crossing/load.soar"
```

The translator prints the PTA tuple of each agent and writes the PRISM model next to `load.soar`, named after its folder (here `models/railroad-crossing/railroad-crossing_translated.pm`).

### 4. Check the model in PRISM

```bash
cd models/railroad-crossing
prism railroad-crossing_translated.pm railroad-crossing.props -const travel_delay=7,mechanical_delay=3 -ptamethod digital
```

`-ptamethod digital` uses the digital clocks engine, and `-ptamethod games` uses the stochastic games engine. See `models/attention/README.md` for the Attention constants.

---

## Simulations

The scripts in `simulations/` run the original Soar agents through Soar's SML interface so their results can be compared with PRISM. Set `SOAR_BIN` to the `bin` folder of your Soar install first. See the README in each folder for the commands.

---

## Features

- ✅ One PTA per Soar agent, composed through synchronization on shared signal labels
- ✅ Timing counters translated into clocks with guards and invariants
- ✅ Numeric operator preferences translated into probabilistic transitions
- ✅ Unweighted operator choices and unbounded response times kept nondeterministic
- ✅ No annotation of the Soar model needed: variable roles come from how productions use them

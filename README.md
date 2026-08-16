# Space Data Exploration

A hands-on exploration of how space data works, from file formats and standards to analysis and visualization.

## About This Repository

Space missions generate enormous amounts of data, but understanding that data involves more than loading a file and creating a visualization. The data has to be organized, described, exchanged, interpreted, and eventually transformed into something useful for people or organizations.

Rather than treating space datasets as black boxes, I want to understand the structure behind them: how the files are organized, what the values represent, which standards define them, and how Python can be used to explore and visualize the information.

## What I’m Exploring

### Topics may include:

* Space mission data formats
* CCSDS standards
* Orbital and ephemeris data
* Coordinate and reference systems
* Remote sensing data
* APIs and data retrieval
* Data parsing and transformation
* Python data analysis
* Data visualization
* Information architecture and data standards

## Projects

### Artemis II Orbital Ephemeris Message

The first project explores an Orbital Ephemeris Message (OEM) associated with NASA’s Artemis II mission.

An OEM tracks where a spacecraft is and how fast it is moving at specific timestamps over a set period. This information can be used to describe the path the spacecraft follows through space.

Rather than immediately parsing the file and plotting the trajectory, I’m starting by examining the file itself and comparing its structure with the Consultative Committee for Space Data Systems (CCSDS) Orbit Data Messages standard.

The exploration will gradually work toward using Python to parse the data and visualize the spacecraft’s trajectory.

Topics include:

* Understanding the structure of an OEM file
* Reading the CCSDS Orbit Data Messages specification
* Metadata and data sections
* Epochs
* Position and velocity
* State vectors
* Reference frames
* Time systems
* Parsing the file with Python
* Organizing the data for analysis
* Visualizing trajectories in 3D

## Repository Structure

As the project grows, notebooks and supporting files will be organized by topic or dataset.

```
space-data-exploration/
├── notebooks/
├── data/
├── screenshots/
└── README.md
```

The exact structure will evolve as I learn what works best for the different types of data being explored.

## Approach

Since I’m using these projects as a way to learn rather than simply produce a finished result, it means the notebooks may spend time on questions that could otherwise be solved with a library or a few lines of existing code. When possible, I want to understand what is happening underneath those abstractions before relying on them.

The approach will be:
```
inspect
↓ 
understand 
↓ 
parse 
↓ 
analyze 
↓ 
visualize
```
The notebooks also serve as a record of this learning process, including questions, observations, mistakes, and discoveries along the way.

## Tools

The main tools will vary by project, but will primarily include:

* Python
* Jupyter
* pandas
* Plotly

Additional libraries will be introduced when a dataset or question gives me a reason to learn them.

## Why Space Data?

Space missions bring together many areas I’m interested in: complex systems, data standards, information architecture, scientific datasets, programming, and visualization.

Working with real-world mission data gives me a way to explore how these pieces fit together while building practical skills in Python and data analysis.
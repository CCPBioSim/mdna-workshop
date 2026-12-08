# MDNA Workshop

[![ci](https://github.com/ccpbiosim/mdna-workshop/actions/workflows/build.yaml/badge.svg?branch=main)](https://github.com/ccpbiosim/mdna-workshop/actions/workflows/build.yaml)
[![latest](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fccpbiosim.github.io%2Fassets.json&query=%24.containers.mdna-workshop.latest&labelColor=grey&logo=github&logoColor=white&label=latest&color=purple)](https://github.com/ccpbiosim/mdna-workshop/pkgs/container/mdna-workshop)
[![issues](https://img.shields.io/github/issues/ccpbiosim/mdna-workshop?logo=github&labelColor=grey)](https://github.com/CCPBioSim/mdna-workshop/issues)
[![pr](https://img.shields.io/github/issues-pr/ccpbiosim/mdna-workshop?logo=github&labelColor=grey)](https://github.com/CCPBioSim/mdna-workshop/pulls)

This workshop source repository contains the build recipe for a docker container derived from the CCPBioSim JupyterHub image. This container adds the necessary software packages and notebook content to form a deployable course container.

## How to Use

This training course is deployed on the [CCPBioSim](www.ccpbiosim.org/training) website via our cloud infrastructure, however you can deploy on your own machine with docker.

Pull the container from our repository::

    docker pull ghcr.io/ccpbiosim/mdna-workshop:latest

In our containers we are using the JupyterHub default port 8888, so you should
forward this port when deploying locally::

    docker run -p 8888:8888 ghcr.io/ccpbiosim/mdna-workshop:latest

## Authors

Workshop Content Authors:

- Thor van Heesch
- Jocelyne Vreede

## Contact

Please direct all comments and queries to [Thor van Heesch](mailto:t.vanheesch@uva.nl), [Jocelyne Vreede](mailto:j.vreede@uva.nl)
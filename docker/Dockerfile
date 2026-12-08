# Start with BioSim base image.
ARG BASE_IMAGE=latest@sha256:9396d59c0b195cb365875343f26a67ef27a6a6260d32be3fcb29323f8bb0ca05
FROM ghcr.io/ccpbiosim/jupyterhub-base:$BASE_IMAGE

LABEL maintainer="James Gebbie-Rayet <james.gebbie@stfc.ac.uk>"

# Switch to jovyan user.
USER $NB_USER
WORKDIR $HOME

# Install workshop deps
RUN conda install -y -c conda-forge \
    conda-forge::nglview=4.0.1 \
    conda-forge::ipywidgets=8.1.9
RUN pip install --no-cache-dir \
    numpy==2.2.6 \
    mdtraj==1.11.2 \
    mdna==0.2.0 \
    molviewspec==1.8.1 \
    matplotlib==3.11.2 \
    seaborn==0.13.2

COPY docker/fix-nglview.sh /tmp/fix-nglview.sh
RUN bash /tmp/fix-nglview.sh

# Clone workshop contents
COPY --chown=1000:100 content/ ./
# RUN rm -rf AUTHORS LICENSE README.md docker .git .github

# Copy lab workspace
COPY --chown=1000:100 docker/default-37a8.jupyterlab-workspace /home/jovyan/.jupyter/lab/workspaces/default-37a8.jupyterlab-workspace

# Always finish with non-root user as a precaution.
USER $NB_USER
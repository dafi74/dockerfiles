FROM openhpi/docker_exec_phusion

LABEL org.opencontainers.image.vendor="AutoPING Team"
LABEL org.opencontainers.image.authors="niklas.gromeleit@tu-ilmenau.de"
LABEL org.opencontainers.image.title="Python 3.13 execution environment for CodeOcean"
LABEL org.opencontainers.image.description="This image provides a Python 3.13 environment with custom JSON message output and turtle support."
# LABEL org.opencontainers.image.url="https://github.com/openHPI/dockerfiles"

LABEL run_command="python3 -B /usr/lib/python3.13/webpython.py -f %{filename}"
LABEL test_command="python3 -B -m unittest --verbose %{module_name}"

# --------------------------------------------------
# Install Python 3.13
# --------------------------------------------------
RUN add-apt-repository -y ppa:deadsnakes/ppa --no-update

RUN install_clean \
    python3.13 \
    python3.13-dev \
    python3.13-venv \
    python3-pip \
    python3-tk

# --------------------------------------------------
# Set Python 3.13 as default
# --------------------------------------------------
RUN update-alternatives --install /usr/bin/python3 python3 /usr/bin/python3.13 1

RUN update-alternatives --set python3 /usr/bin/python3.13

# --------------------------------------------------
# Bootstrap pip
# --------------------------------------------------
RUN python3.13 -m ensurepip --upgrade || true

# --------------------------------------------------
# Install Python packages
# --------------------------------------------------
RUN python3.13 -m pip install \
    --break-system-packages \
    --no-cache-dir \
    pylint==3.2.5 \
    bitstring \
    requests \
    py-sudoku \
    matplotlib \
    numpy \
    beautifulsoup4 \
    pandas

# --------------------------------------------------
# Environment variables
# --------------------------------------------------
ENV PYTHONPATH=$PYTHONPATH:/usr/lib/python3.13:/workspace
ENV PATH=/usr/lib/python3.13:$PATH

# --------------------------------------------------
# Add custom files
# --------------------------------------------------
ADD assess.py /usr/lib/python3.13/assess.py

ADD webpython.py /usr/lib/python3.13/webpython.py

# --------------------------------------------------
# Replace turtle implementation
# --------------------------------------------------
RUN rm -f /usr/lib/python3.13/turtle.py

ADD turtle.py /usr/lib/python3.13/turtle.py
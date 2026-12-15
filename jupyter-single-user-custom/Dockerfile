
FROM jmugu/jupyterhub-k8s-singleuser-sample:4.3.4
WORKDIR /home/jovyan
COPY requirements.txt .
USER root
RUN apt-get update -y && \
    apt-get install -y --no-install-recommends \
        bash \
        curl \
        vim \
        nano \
        jq \
        ca-certificates && \
    rm -rf /var/lib/apt/lists/*
RUN chown jovyan:users requirements.txt
ENV PATH="/home/jovyan/.local/bin:${PATH}"
USER jovyan
RUN pip install --no-cache-dir -r requirements.txt


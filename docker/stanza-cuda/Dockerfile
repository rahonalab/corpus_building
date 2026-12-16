# Stanford stanza with GPU support (pytorch/cuda)
FROM pytorch/pytorch:2.8.0-cuda12.8-cudnn9-runtime
RUN apt update && \
    apt install -y software-properties-common gcc build-essential git bash python3-pip python3-dev screen tree
RUN python3 -m pip install pyconll conllu transformers sentencepiece peft
RUN python3 -m pip install -U "brotli>=1.2.0"
RUN python3 -c "import brotli, importlib.metadata as m; print('brotli', m.version('Brotli'), 'httpx2', m.version('httpx2'))"
RUN python3 -m pip install  "git+https://github.com/stanfordnlp/stanza.git@dev"
# Replace gid/uid with your current user's
RUN groupadd -g 12029 parser && useradd -m -u 12029 -g parser parser
CMD ["/bin/bash"]

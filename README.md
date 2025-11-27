FROM Python 3.10
WORKDIR ./app
COPY /app
Run pip install requirements.txt

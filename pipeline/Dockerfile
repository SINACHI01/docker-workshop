FROM python:3.13.15

RUN pip install pandas pyarrow

WORKDIR /code
COPY pipeline.py .

ENTRYPOINT ["python", "pipeline.py"]



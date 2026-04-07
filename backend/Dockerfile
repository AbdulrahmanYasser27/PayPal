
FROM alpine:3.18


RUN apk add --no-cache python3 py3-pip


WORKDIR /app


COPY requirements.txt .
RUN pip3 install --no-cache-dir -r requirements.txt


COPY . .


EXPOSE 5000


CMD ["gunicorn", "--bind", "0.0.0.0:5000", "--workers", "2", "app:app"]

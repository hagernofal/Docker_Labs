# FROM python:3.9

# WORKDIR /app

# COPY app.py .

# CMD ["python", "app.py"]

#########################################

FROM python:3.9-slim AS builder
WORKDIR /app
COPY app.py .

FROM alpine:3.18
RUN apk add --no-cache python3
WORKDIR /app

COPY --from=builder /app/app.py . 

CMD ["python3", "app.py"]
FROM python:3.11-slim

RUN useradd --system --no-create-home --uid 10101 user_app

WORKDIR /app

COPY --chown=user_app:user_app app.py /app/app.py

USER user_app

EXPOSE 8080

CMD ["python", "app.py"]
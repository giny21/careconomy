FROM python:3

WORKDIR /app

COPY api/requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

EXPOSE 80
CMD [ "python", "-m", "http.server", "80","--cgi"]
FROM python:3.13.15-slim

COPY --from=ghcr.io/astral-sh/uv:latest /uv /bin/

WORKDIR /code
ENV PATH="/code/.venv/bin:$PATH"

COPY pyproject.toml  .python-version uv.lock ./

RUN uv sync --locked --no-install-project

COPY README.md ./
COPY src ./src

RUN uv sync --locked



# RUN pip install pandas pyarrow
# WORKDIR /code
COPY pipeline.py .

ENTRYPOINT ["python", "pipeline.py"]



# FROM python:3.13.15-slim

# COPY --from=ghcr.io/astral-sh/uv:latest /uv /bin/

# WORKDIR /code

# COPY pyproject.toml .python-version uv.lock ./

# RUN uv sync --locked --no-install-project

# COPY src ./src

# RUN uv sync --locked



# # Start with slim Python 3.13 image
# FROM python:3.13.10-slim

# # Copy uv binary from official uv image (multi-stage build pattern)
# COPY --from=ghcr.io/astral-sh/uv:latest /uv /bin/

# # Set working directory
# WORKDIR /app

# # Add virtual environment to PATH so we can use installed packages
# ENV PATH="/app/.venv/bin:$PATH"

# # Copy dependency files first (better layer caching)
# COPY "pyproject.toml" "uv.lock" ".python-version" ./

# RUN uv sync --frozen --no-install-project
# # Install dependencies from lock file (ensures reproducible builds)
# RUN uv sync --frozen

# # Copy application code
# COPY pipeline.py pipeline.py

# # Set entry point
# ENTRYPOINT ["uv", "run", "python", "pipeline.py"]
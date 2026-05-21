# Devcontainer Dependency Cache

## Problem

The devcontainer currently installs Python dependencies in `postCreateCommand`. This makes dependency installation part of container creation instead of image build, so recreating the container can download and reinstall the same packages repeatedly.

The devcontainer configuration also lives one level above the Python project, so dependency paths must explicitly point to `poc-rag-eadconect/requirements.txt`.

## Intended Behavior

The devcontainer image should install system packages and Python project dependencies during Docker image build. Docker should reuse cached layers when `requirements.txt` does not change.

The post-create phase should not download or reinstall project dependencies.

## Non-Goals

- Do not cache `.env`, course materials, ChromaDB data, prompts, or generated local data in the image.
- Do not change the Python dependency list.
- Do not switch dependency managers.
- Do not add production deployment behavior.

## Acceptance Criteria

- Python dependencies from `poc-rag-eadconect/requirements.txt` are installed in the Docker image.
- Rebuilding the devcontainer can reuse the dependency layer when `requirements.txt` is unchanged.
- `postCreateCommand` does not run `pip install`.
- The Docker build context does not include `.env`, `data/materials/`, or `chroma_db/` contents.
- The VS Code workspace opens inside the Python project folder.

## Data, Security, and Privacy

- Secrets involved: `.env` must not be copied or sent into the Docker build context.
- User-provided materials involved: `data/materials/` must not be copied or sent into the Docker build context.
- Generated data involved: `chroma_db/` must not be copied or sent into the Docker build context.
- Logging restrictions: dependency installation logs must not print secrets or local material contents.

## Implementation Notes

- Set the devcontainer build context to the repository root so the Dockerfile can copy `poc-rag-eadconect/requirements.txt`.
- Copy only `requirements.txt` before running `pip install`, keeping the dependency layer stable.
- Use a BuildKit pip cache mount to avoid redownloading wheels when the dependency layer is invalidated.
- Add a runtime pip cache volume for ad hoc installs during development.

## Verification

- Run `docker build -f .devcontainer/Dockerfile .` or rebuild the devcontainer from VS Code.
- Confirm a second rebuild reuses the dependency installation layer when `requirements.txt` is unchanged.
- Confirm `python -m pip check` succeeds inside the container.


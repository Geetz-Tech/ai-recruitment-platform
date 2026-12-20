# Contributing

Thanks for looking at this project. It is mainly a showcase of how I design
enterprise backend systems, but suggestions and issues are welcome.

## Running locally

See [QUICKSTART.md](QUICKSTART.md) for setup, and [ARCHITECTURE.md](ARCHITECTURE.md)
for how the system is structured.

## Ground rules

- Keep secrets out of commits. Use `.env.example` as the template and keep
  your real `.env` local.
- New endpoints should follow the existing pattern: router -> service -> model,
  with Pydantic schemas at the boundary.
- Add or update tests in `tests/` when you change behaviour.

## Reporting issues

Open an issue with what you expected, what happened, and the steps to
reproduce it. Small, clear reports get fixed fastest.

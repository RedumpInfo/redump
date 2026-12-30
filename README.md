# redump.info

This is the source code behind [redump.info](https://redump.info/), a disc preservation database dedicated to collecting and sharing verified information about optical media.

The website was developed from scratch by [superg](https://github.com/superg/) as a replacement for redump.org after the old site became unreliable under constant bot traffic and there was no practical way for the community to maintain or improve its aging codebase. Rather than carrying those limitations forward, [vgindex](https://github.com/superg/vgindex) was developed to provide a reliable, maintainable foundation shaped around modern optical disc preservation workflows and the long-term needs of the redump.info community. The site continues to be maintained to support the needs of the redump.info project, with this repository acting as the current location for pushing updates to the server.

## Technical Stack

- **Rust 2021**, **Axum**, and **Tokio**
- **Askama** server-rendered HTML templates
- **Pico CSS**, **HTMX**, and **Vanilla JavaScript**
- **PostgreSQL** with **SQLx**
- **Docker Compose** and **Caddy**

To run locally, install [Rust](https://rust-lang.org/tools/install/), [Docker](https://docs.docker.com/engine/install/), create an [`.env`](./.env.example) file, then run `docker compose up --build`

## License

This project is licensed under the [GNU Affero General Public License v3.0](LICENSE).

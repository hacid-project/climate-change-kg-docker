# climate-change-kg-docker
Docker setup for Climate Change Knowledge Graph instance

> **Superseded** by the setup in
> [`deployment/`](https://github.com/hacid-project/climate-change-kg/tree/main/deployment) of
> [hacid-project/climate-change-kg](https://github.com/hacid-project/climate-change-kg). There,
> [knowledge-graph-serve](https://github.com/miguel76/knowledge-graph-serve) loads each new release from Zenodo by
> itself, behind an nginx installed on the server whose certificate is renewed automatically. Its
> [README](https://github.com/hacid-project/climate-change-kg/blob/main/deployment/README.md) describes the setup and
> the move from this repository, including how to keep the cases endpoint (`/climate-change-kg-cases/sparql`), the one
> part of this setup it does not cover. The instructions below describe the previous setup and are kept for reference.

## Get the RDF Dump

Get the RDF dump file in one these two ways:
- download latest release from https://doi.org/10.5281/zenodo.24305088
- generate it with the code at https://github.com/hacid-project/climate-change-kg

First method is recommended unless you are a KG developer updating the data source mapping.

## Install Services

```shell
git clone https://github.com/hacid-project/climate-change-kg-docker
cd climate-change-kg-docker
./build-lodview-img.sh
```

## Run

```shell
sudo docker compose up
```

## Create Triple Store

Go to http://keng.istc.cnr.it:7200/repository/create/graphdb.

Create a new repository called `climate-change-kg`.

## Load Data

Go to http://keng.istc.cnr.it:7200/import#user.

Upload the RDF dump to the `climate-change-kg` repository.

## Update SSL Certificate

```shell
sudo docker compose run certbot renew
```

```shell
sudo docker compose restart out-facing
```

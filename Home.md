# Data PULL

A library for pulling data from external JSON resources into a Enonic XP repository to be used in an APP or as migration to Enonic XP.

## Why?

When developing APPs you often need some external data to search in or add to your app. This library can be used to pull data from an external endpoint and save it to a repository. When the data is in Enonic XP you can use it to create a search App or use the data to create fast search and lookups.

## How?

Data PULL uses a configuration for pulling and storing data.

The configuration contains of two parts. The first is the PULL part that is a configuration where to find data. The second part is the STORE. The STORE is the configuration for where to store the data from the PULL. Data retrieved from PULL can be looped, edited and stored in an new repository with minimal of configuration
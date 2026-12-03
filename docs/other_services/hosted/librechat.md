# LibreChat

[LibreChat](https://www.librechat.ai/) is an open-source web interface designed for interacting with Large Language Models (LLMs), providing a user-friendly platform for accessing LLM inference backends while ensuring privacy.

eResearch Solutions hosts an instance at [https://librechat.otago.ac.nz](https://librechat.otago.ac.nz), intended to be used as a user-friendly interface to [our LLM gateway](llm.md).


## Local Data Processing
The LibreChat web application is hosted on-campus, and when combined with the self-hosted `ONCAMPUS` LLM models, provides a solution that **completely operates on-campus** without relying on any external/cloud-based services.

Be aware though that any of the following will *NOT* meet local data processing requirements:

  * when using **cloud LLM models** (i.e. any model not prefixed with "`ONCAMPUS/`")
  * when enabling **Web Search**, search queries are proxied through a local metasearch proxy to various Internet search providers, and may leak data in the query


## Access
Access to [https://librechat.otago.ac.nz](https://librechat.otago.ac.nz) is available on-campus to all staff and students, but you will need to request a personal access token on  [our LLM gateway](llm.md).. 

This system is intended for research-related usecases only.

## Models
Specific models are made available via the [eResearch LLM proxy](llm.md)

## Initial Setup
On first login, the model list will be empty; You will need to connect your LibreChat profile with the eResearch LLM proxy using your **personal API access key** that will have been provided to you.

  * Click `My Agents` at the top,
  * Go to 'llm.uod' and click the cog icon to set the `API key`
  * In the dialog, set key expiration to `Never` (or as desired), 
  * then in the `llm.uod API key` field, enter your personal access token (the string starting with `sk-....`)

The model list should now be populated with the models that are accessible to you.

## Usage
For general usage information, please refer to the LibreChat documentation - [https://www.librechat.ai/docs](https://www.librechat.ai/docs)

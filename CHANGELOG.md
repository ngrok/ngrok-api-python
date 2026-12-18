<!-- Code generated for API Clients. DO NOT EDIT. -->
## 0.20.0
* Docs: recommend [access tokens](https://ngrok.com/docs/iam/access-tokens) over legacy API keys. `NGROK_API_KEY` accepts either.

## 0.19.0
* Add support for `resolves_to` on Reserved Domains.
* Deprecate API filtering via `id` and `url` query parameters. Please migrate to the filtering syntax described in [API Filtering](https://ngrok.com/docs/api/api-filtering).

## 0.18.0
* Add support for CEL filtering when listing resources.
* Add support for service users
* Add support for `vault_name` on Secrets
* Make `pooling_enabled` on Endpoints optional

## 0.17.0
* Change endpoint filtering query parameters to `id` and `url`.
* Add support for getting secrets by vault.

## 0.16.0
* Add support for `ids` and `urls` query parameters when listing endpoint resources. 

## 0.15.1
* Un-pin specific version of `requests`

## 0.15.0
* Add support for `vaults`
* Add support for `secrets`

## 0.14.0
* Renamed `upstream_proto` to `upstream_protocol` for `endpoint` resources
* Added support for `pooling_enabled` on Endpoints

## 0.13.0
* Added support for Cloud Endpoints (currently in private beta).
* Renamed `principal_id` to `principal` for `endpoint` resources

## 0.12.0
* Renamed the Policy Module to the Traffic Policy Module on HTTP Edge Routes, TCP Edges, and TLS Edges, which allows you to configure rules that can be used to influence and control traffic to and from your upstream service. The Traffic Policy itself is now specified as either a JSON or YAML string.

## 0.11.0

* Added support for the Bot User API. The Bot User API allows you to manage the bots that are registered to your ngrok account. You can automate the creation, management, and deletion of bot users in your account.

* Added support for the Policy Module on HTTP Edge Routes, TCP Edges, and TLS Edges, which allows you to configure rules that can be used to influence and control traffic to and from your upstream service.

## 0.10.0

ENHANCEMENTS:

* Added `owner_id` field to the `api_key`, `credential`, and `ssh_credential` resources. If supplied at credential creation, ownership will be assigned to the specified User or Bot. Only admins may specify an owner other than themselves. Defaults to the authenticated User or Bot.
* Added `failover_backend`, `http_response_backend`, and `tunnel_group_backend` resources. A Failover backend defines failover behavior within a list of referenced backends. Traffic is sent to the first backend in the list. If that backend is offline or no connection can be established, ngrok attempts to connect to the next backend in the list until one is successful.

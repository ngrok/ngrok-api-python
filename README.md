<!-- Code generated for API Clients. DO NOT EDIT. -->

# ngrok API client library for Python

This library wraps the [ngrok HTTP API](https://ngrok.com/docs/api) to make it
easier to consume in Python.

## Installation

This library is published on [PyPi](https://pypi.org/project/ngrok-api/):

    pip install ngrok-api

## Support

The best place to get support using this library is by opening a [new GitHub issue](https://github.com/ngrok/ngrok-api-python/issues/new/choose). For account or billing questions, contact [ngrok support](https://ngrok.com/support).

## Documentation

A quickstart guide and a full API reference are included in the [ngrok python API documentation](https://python-api.docs.ngrok.com).

## Quickstart

Please consult the [documentation](https://python-api.docs.ngrok.com) for additional examples.

Create an [access token](https://ngrok.com/docs/iam/access-tokens) with the scopes your API calls require. Set
`NGROK_API_KEY` to the token. Grant the token `ip-policies:write` to create the policy and rules.

    import os
    import ngrok

    client = ngrok.Client(os.environ["NGROK_API_KEY"])

    # List all online tunnels
    for t in client.tunnels.list():
        print(t)

    # Create an IP policy that allows traffic from some subnets
    policy = client.ip_policies.create()
    for cidr in ["24.0.0.0/8", "12.0.0.0/8"]:
        client.ip_policy_rules.create(cidr=cidr, ip_policy_id=policy.id, action="allow")

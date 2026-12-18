..
  Code generated for API Clients. DO NOT EDIT.

Client
=====================================

:class:`~ngrok.Client` is the root object of the `ngrok-api` library. Construct
a Client with an `access token <https://ngrok.com/docs/iam/access-tokens>`_. Then you can access API Services as properties of the
Client object:

::

    import os
    import ngrok

    # construct the api client
    client = ngrok.Client(os.environ["NGROK_API_KEY"])

    # list all ip policies
    for policy in client.ip_policies.list():
        print(policy)

    # create an ngrok agent authtoken
    cred = client.credentials.create()
    print(cred)

.. automodule:: ngrok
    :members: Client
    :undoc-members: Client

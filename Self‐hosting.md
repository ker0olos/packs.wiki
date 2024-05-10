Our team does not provide support about self-hosting and won't help you setup self-hosted instances, asking for help in the discord server will only result in you getting muted.

<img align="right" width="300" src="https://github.com/ker0olos/fable/assets/52022280/99e26159-b345-4f39-877d-d65a599e64c9"/>
<img align="right" width="300" src="https://github.com/ker0olos/fable/assets/52022280/0da2f17b-9eb0-4883-8d66-a24707f6ac3a"/>

### Deno Deploy

1. Fork this repo   
2. Go to <https://dash.deno.com>
3. Click New Project
4. Select your fork of Packs
6. Go down to `Build step` and paste `deno task build`
6. Go down to `Entrypoint` and select `main.ts`
7. Click Deploy Project
8. Wait for it to finish.
9. Click `Add environmental variables` and then add the following:
* `API_ENDPOINT` is your Fable bot interactions url plus /api at the end (eg https://fable.deno.dev/api) (required)
* `DISCORD_CLIENT_ID` is your discord app client id (required)
* `DISCORD_CLIENT_SECRET` is your discord app client secret  (required)

Our team does not provide support about self-hosting and won't help you setup self-hosted instances, asking for help in the discord server is only allowed if you find an issue or something missing from this wiki, please read carefully.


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

<br clear="right">

### Enable Discord logging

<img align="right" width="300" src="https://github.com/fable-community/packs/assets/52022280/62f20577-126a-4ea8-a313-9aace06ab6cf"/>

1. Go to the dev portal 
2. Go to OAuth tab on your app
3. Find `Redirects`
4. Add `https://deno_id.deno.dev/callback` (replace deno_id with your packs deno id)
5. Click save


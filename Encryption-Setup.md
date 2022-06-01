1. Extract `PepperKey::SERVER_PUBLIC_KEY` from `libg.so` or use pre-extracted one
2. Patch `randombytes()` function to replace client secret key with known one
3. Redirect from `game.brawlstarsgame.com` to your host
4. Done. Now implement encryption protocol on server side xd
# Marinara Engine

[Marinara Engine](https://github.com/Pasta-Devs/Marinara-Engine) README Blurb:
> A local, AI-powered chat, roleplay, and game engine built around one idea: you install it, you run it, and it just works. Oh, and don't forget about the part where you have fun! ALSO, HEY, LOOK, IT'S FREE.
>
> Created with agentic use in mind, allowing multiple requests at once. Everything is connected. Chat with your characters OOC about your roleplays. Have them create RP scenes for you. All designed with simplicity in mind: we don't want to spend hours on setup, we just want to play.

## Environment Variables

| Key | Value Type | Default | Description |
|-----|------------|---------|-------------|
| AUTO_UPDATE_ENABLED | boolean | true | Marinara Engine updates itself |
| IP_ALLOWLIST | ipv4 addresses | n/a | IPs accepted by the login check |
| TRUSTED_HOSTS | ipv4 and domain | n/a | Hostnames accepted by the login check |
| CSRF_TRUSTED_ORIGINS | ipv4 and domain | n/a | Trusted origins accepted by the login check |
| BASIC_AUTH_USER | string | n/a | Authentication username |
| BASIC_AUTH_PASS | string | n/a | Authentication password |
| ENABLE_EXTERNAL_EXTENSIONS | bool | false | Allows the use of third-party extensions |
| VERSION | string: main, staging | main | GitHub Branch to clone from |
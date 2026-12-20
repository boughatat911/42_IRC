*This project has been created as part of the 42 curriculum by nbougrin, yabounna, oelbied.*

# ft_irc

An IRC server written in C++98. One `poll()` loop serves several clients over non-blocking TCP sockets, without threads or `fork`.

![C++98](https://img.shields.io/badge/C%2B%2B98-00599C?logo=cplusplus&logoColor=white) ![1337](https://img.shields.io/badge/1337-42%20Network-000000?logo=42&logoColor=white)

## Features

- Password authentication and registration with `PASS`, `NICK` and `USER`
- Channels with operators: `JOIN`, `PART`, `TOPIC`, `INVITE`, `KICK`, `MODE`
- Private and channel messages with `PRIVMSG`, and `QUIT`
- Channel modes: `i` (invite only), `t` (topic restricted), `k` (key), `o` (operator), `l` (user limit)
- Clean shutdown on `SIGINT`, `SIGTERM` and `SIGQUIT`
- Bonus: a built-in bot with commands such as `!help`, `!server`, `!about` and `!battle`

## How it works

```mermaid
flowchart LR
    C1[Client] <--> P((poll))
    C2[Client] <--> P
    L[Listening socket] --> P
    P --> R[Line buffer per client]
    R --> D[Command handler]
    D --> CH[Channels]
    CH --> S[send to members]
```

## Project structure

```
Mandatory/
  includes/   class declarations
  srcs/       Server, Client, Channel
  tools/      one file per command group
Bonus/        the same server plus the bot
```

## Build and run

Requires a C++ compiler and Make.

```bash
git clone https://github.com/boughatat911/42_IRC.git
cd 42_IRC
make            # ./ircserv
make bonus      # ./ircserv_bonus
./ircserv 6667 mypassword
```

Connect with any IRC client, or with netcat:

```bash
nc -C 127.0.0.1 6667
PASS mypassword
NICK alice
USER alice 0 * :Alice
JOIN #test
PRIVMSG #test :hello
```

`nc -C` sends CRLF line endings on Linux. On macOS use `nc -c`.

## Authors

- [Naoufal Bougrine](https://github.com/boughatat911) ([nbougrin](https://profile.intra.42.fr/users/nbougrin))
- [yabounna](https://profile.intra.42.fr/users/yabounna)
- [oelbied](https://profile.intra.42.fr/users/oelbied)

## References

- [RFC 1459: Internet Relay Chat Protocol](https://www.rfc-editor.org/rfc/rfc1459)
- [Beej's Guide to Network Programming](https://beej.us/guide/bgnet/)

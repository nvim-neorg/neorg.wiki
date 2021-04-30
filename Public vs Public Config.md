# The Difference Between `module.public` and `module.config.public`

You may be asking yourself - why do I need two public and private tables? Can't I just use one? Which one should I use on which occasion?

To put it simply, this is your answer:
- The `module.public` table is for exposing *functionality*, allowing other modules to interface with you, to change your behaviour. Here you should only put functions, not variables (you can, but it's not recommended).
- The `module.config.public` table is for exposing *configuration options*, changing how you are *going* to behave. That's what the distinction is. This is where you want all your juicy variables that can be changed by the user. If you don't want them to be changed by the user, just use `module.config.private`.
- The `module.private` table is just a throwaway place for private functions that can ease your development and make repetitive tasks easier.

### Still got questions?
Ask away on the [discord](https://discord.gg/T6EgTAX7ht), I'm always happy to help!

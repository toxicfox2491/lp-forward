# GIVE ME MY RENDERER | lp-forward

<img width="1532" height="620" alt="17466" src="https://github.com/user-attachments/assets/4dfdf0e6-d0af-409f-9795-8d0957c7264d" />
everyday I stray this game further away from god <img width="349" height="161" alt="image" src="https://github.com/user-attachments/assets/95909cf8-2cd0-4765-8644-96c71777b66a" />


# description
an extremely small (2KB's is intentional) replacement for lockdown protocol's first executable to let the user pass renderer arguments!
the dev's (thankfully) didn't strip vulkan out entirely meaning linux users can have a better experience


for some context the original executable used to try pass -dx11, the game ultimately always launched with dx12 tho? but since -dx11 was set the user couldn't set the renderer themself, this fixes that
# flags
here's the current flags:
> theres no flag for vulkan since it'll launch with it by default
* ```LP_DX11=1```
* ```LP_DX12=1```

# installation
I know this probably isn't needed by most of you

but encase you don't know how to install this, head over to [installation](https://github.com/toxicfox2491/lp-forward/blob/main/installation/readme.md)

# building
if you intend to compile it yourself you'll need mingw
then run ./build.sh

(it assumes you have the game in the default install dir, change it if needed)

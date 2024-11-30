# env setup

> pre requirements: nodejs npm yarn

1. install bmx plugin
2. `cp package.src.json package.json`
	- our package.json is merged with script, so copy a temp package.json to install dependencies
3. install dependencies use `yarn`

I strongly recommand you to put `bmx`, `symbol outline`, on the left sidebar.

The effect is as follows:

There are some predefined tasks to make your dev journey easier:

- rollup build watch -- generate package.json, build for production, watch change.
- tsc build -- build for debug, watch change.
- Run Extension.

There are some scripts:

use node rollup.config.mjs -- to generate package.json

![image](https://github.com/user-attachments/assets/fc3e99db-f874-40bb-88cb-71a4eef34469)

during debug dev, do the following things to quick start:
1. run `node rollup.config.mjs` to generate package.json for vscode
2. click task ☕ `tsc build` in `bmx quick run view` to compile typescript code
3. click `Run Extension` in `bmx quick run view` to run and debug code
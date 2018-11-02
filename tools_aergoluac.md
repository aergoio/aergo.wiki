# Overview

**aergoluac** is a command line tool that compile lua script to binary code for contract

For a list of all commands known to **aergoluac**, simply run it with no arguments
<pre><code>
Usage:
  aergoluac [flags] srcfile bcfile

Flags:
  -a, --abi string   abi filename
  -h, --help         help for aergoluac
      --payload      print the compilation result consisting of bytecode and abi
</code></pre>

# Examples
## out to file
<pre><code>$ aergoluac test.lua test.bc -a test.abi</code></pre>
## out to console
<pre><code>$ aergoluac test.lua --payload</code></pre>
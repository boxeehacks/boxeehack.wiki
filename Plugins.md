Boxee+ has a very simple plugin system (since 1.4.0). It allows developers to expand the functionality of the BoxeeBox.

Plugins are stored in /data/plugins (/plugins via ftp). They are structured as follows:

<pre>
data
+- plugins
   +- myplugin
      +- bin          - gets added to the path automatically
      +- init.sh      - should accept "start" and "stop" parameters
</pre>

An example of the simplest version of such a plugin:

<pre>
#!/bin/sh
if [ "$1" == "start" ]; then
        echo "Plugin Started"
elif [ "$1" == "stop" ]; then
        echo "Plugin Stopped"
else
        echo "Unknown command"
fi
</pre>
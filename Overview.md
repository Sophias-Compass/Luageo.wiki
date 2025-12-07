Luageo is written using three languages Lua, MetaPost and ConTeXt. Each has a specific role, and they all talk to each other.

* Lua does calculations and data handling. It's extremely fast. The lua code is in t-luageo.lmt. The map data are stored as lua tables constructed from the data files in the data folder. Lua uses this data to construct paths for MetaPost.
* MetaPost is the graphic artist, turning output from Lua a picture. MetaPost draws paths with different pens, colors, and transparency. It handles basic scaling and rotation. It adds annotations, labels and other graphical elements, if needed.
* ConTeXt is the typesetter, making words and formulas, and arranging everything on pages, including the diagrams produced by MetaPost.


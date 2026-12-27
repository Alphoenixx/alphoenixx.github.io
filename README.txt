ANKAN SADHU - ACADEMIC WEBSITE

FILES
-----
index.html                    Biography, research map, papers and profile links
style.css                     Desktop and mobile layouts
assets/icons.svg              Menu and toolbar icons
assets/research-landscape.svg Original research map, retained for reference

The header shows the cube graph with three-qubit basis labels. The diagram
is inline SVG in index.html and is hidden on narrow phone screens.

The Research Landscape is a static diagram. Edit its labels in index.html.
The last script draws the connections and topic symbols on a canvas.
Keep each data-node name in sync with the layout in style.css and the edges
in the script. Dashed lines mark the subject currently being learned.

Open index.html in a browser to preview the site. No build step or external
dependencies are required. The map drawing, clock and current section
indicator use JavaScript. The topic labels and navigation work without it.

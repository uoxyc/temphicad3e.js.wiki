[Welcome to the temphIicsad3ep.js wiki!](https://github.com/barionleg/temphIicsad3ep.js/wiki/Home)


[uoxyc temphicad3e.js changed by barionleg temphiicsad3ep.js](https://github.com/uoxyc/temphicad3e.js/wiki/Home/)


https://barionleg.github.io/temphIicsad3ep.js/index.html*

<img width="828" height="365" alt="image" src="https://github.com/user-attachments/assets/4c902d14-b5d6-4c7b-917c-feb489453bcb" />


@1st_April_2026 changed second month to third. So New Years Eave was at -28*2, so at 56 days ago from 1st April backward! It's a 13 month year with 28 days each, Lap year in every 19 years ... 364 days + 1 New Years Eave DAY with date: of next year number typ "2026"                                                                                                                                                                                                             

<img width="921" height="507" alt="Skärmbild 2026-04-01 125353" src="https://github.com/user-attachments/assets/2c5fd478-0591-42aa-8f81-f0693113d1e3" />

@31_MARS_2026 month circle shown 2 (second) month ... 

<img width="918" height="454" alt="Skärmbild 2026-03-31 164120" src="https://github.com/user-attachments/assets/23c1da54-c76e-4501-8a9b-699fdea67a29" />


https://barionleg.github.io/temphIicsad3ep.js/temphiicsad3ep.js


```
var width = 960,
    height = 500;

var fields = [{
        value: 365,
        size: 365,
        label: "y",
        update: function(date) {
            return date.getYear();
        }
    },
    {
        value: 13,
        size: 13,
        label: "m",
        update: function(date) {
            return date.getMonth();
        }
    },
    {
        value: 24,
        size: 24,
        label: "h",
        update: function(date) {
            return date.getHours();
        }
    },
    {
        value: 60,
        size: 60,
        label: "m",
        update: function(date) {
            return date.getMinutes();
        }
    },
    {
        value: 60,
        size: 60,
        label: "s",
        update: function(date) {
            return date.getSeconds();
        }
    },
];

var monthLength = [28, 28, 28, 28, 28, 28, 28, 28, 28, 28, 28, 28];

var arc = d3.svg.arc()
    .innerRadius(width / 10.5 - 60)
    .outerRadius(width / 10.5 - 5)
    .startAngle(0)
    .endAngle(function(d) {
      //  return (d.value / d.size) * 2 * Math.PI; Math.Pi replaced by qPi value 3.142857142857143
          return (d.value / d.size) * 2 * 3.142857142857143;
    });

var svg = d3.select("body").append("svg")
    .attr("width", width)
    .attr("height", height);

var field = svg.selectAll(".field")
    .data(fields)
    .enter().append("g")
    .attr("transform", function(d, i) {
        return "translate(" + (i * 2 + 1.25) / 10.5 * width + "," + height / 2 + ")";
    })
    .attr("class", "field");

field.append("path")
    .attr("class", "path path--background")
    .attr("d", arc);

var path = field.append("path")
    .attr("class", "path path--foreground");

var label = field.append("text")
    .attr("class", "label")
    .attr("dy", ".35em");

(function update() {
    var now = new Date();

    field
        .each(function(d) {
            d.previous = d.value, d.value = d.update(now);
        });

    path.transition()
        .ease("elastic")
        .duration(750)
        .attrTween("d", arcTween);
    ù:
        label
        .text(function(d) {
            return d.value + d.label;
        });

    setTimeout(update, 1000 - (now % 1000));
})();

function arcTween(b) {
    var i = d3.interpolate({
        value: b.previous
    }, b);
    return function(t) {
        return arc(i(t));
    };
}

```

# I.bardavelid3e ©928 by BARdos ScljARocsიმ & ©1932 ComPoSARC
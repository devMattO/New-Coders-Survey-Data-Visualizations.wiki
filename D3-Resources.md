# D3 Resources

![](https://assets.toptal.io/uploads/blog/category/logo/307/d3js.png)

* [`npm i d3`](https://www.npmjs.com/package/d3)
* [Interesting Line Graph](http://codepen.io/Siddharth11/pen/YPMWeE)
* [Simple Pie Chart Tutorial](https://www.youtube.com/watch?v=DVHZ3kHOaYs)
* [D3 Experimental Environment](http://tributary.io/)
* [Thorough D3 run-through (Frontend Masters)](http://enjalot.github.io/intro-d3/frontendmasters/)
* [D3 Pie Chart Resource](http://d3pie.org/)
* [SVG & D3 Transitions and Selections](https://bost.ocks.org/mike/circles/)
* [Scott Murray D3 Tutorial](http://alignedleft.com/tutorials/d3)
* [D3.js Gallery -- tons of examples](http://christopheviau.com/d3list/gallery.html)
* [C3.js examples](http://c3js.org/examples.html)

# C3 Resources

### How to use:
* Touch [`d3.min.js`](d3js.org) and [`c3.min.js`](https://raw.githubusercontent.com/c3js/c3/master/c3.min.js) in  
 your `public/lib` directory  
* Insert these scripts into `index.html`:  
 `<div id="chart"></div>`
 `<script src="[path to file]/d3.min.js"></script>`  
 `<script src="[path to file]/c3.min.js"> </script>`
* Touch [`c3.min.css`](https://raw.githubusercontent.com/c3js/c3/master/c3.min.css) in `public/css` directory  
   `<link href="/css/c3.css" rel="stylesheet" type="text/css">`
* Touch a JS file (ex. `public/js/c3viz.js`)    
>     var chart = c3.generate({
        bindto: '#chart',
        data: {
          columns: [
            ['Web Developer', 148500, 188000],
            ['Average Career Growth', 150539, 160328]
          ]
        }
>     });

* [Reusable Charts C3js](http://c3js.org/)
* [C3js Github Resources](https://github.com/c3js/c3)
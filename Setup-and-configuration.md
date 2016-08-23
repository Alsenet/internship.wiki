## Freepano
[Documentation here](https://github.com/3d4pi/freepano/wiki/Home/_edit) 
Setup a webserver, for example apache (opening in firefox does also seem to work without server) and Clone the repository using the command with **--recursive**:

    $ git clone --recursive https://github.com/3d4pi/freepano.git

Once you are there you can use the example implementation in freepano/example to start setting up a website with panoramas.



The script [configfromexif.sh](https://github.com/Alsenet/internship/wiki/Automation-Scripts#freepano) was written to automate some of the procedure described here after.

To create panoramas tiles needed for freepano use the bin/pyramid.sh.

The pictures still have to be configured to have arrows and to be shown in the freepano/example/js/main.js it should look something like this (you can find a lot of the different extra possiblities in js/main.js file in the example folder):

    '1462367470_531397': {
             dirName: 'panoramas/result_1462367470_531397-0-25-1',
             coords: {
               lon: 7.04097666666667,
               lat: 46.881005,
             },
             arrow: {
               list: {
                 0: {
                   coords: {
                     lon: -180,
                     lat: -4
                   },
                   target: '1462367471_031397'
                 },
                 1: {
                   coords: {
                     lon: -0,
                     lat: -24
                   },
                   target: '1462367470_031397'
                 }
               }
             }
           },

It can also be configured in an extra file for example by creating a js/panorama_list.js
   
     panorama_list.js:  
        var panorama_list={  
     /*  optionnel      
         defaults: {  
     	(...)  
         },  
         initialImage: '1403179809_224762',  
     */  
         images: {  
    	(...)  
         }  
     }
adding it in the script list in the html.index before main.js:
`'<script src="js/panorama_list.js"></script>'`  
and adding   

    $('#pano').panorama({  
     (....)  
        list: panorama_list  
    (...)  
    });  

or  

    list: $.extend({  
        defaults: {  
        },  
        initialImage: ....  
    }, panorama_list),`  

into main.js .  


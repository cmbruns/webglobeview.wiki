When browsing different projections in GlobeView, the scale, orientation, and shape of the central point on the map will remain the same. For sufficiently small areas (high zoom level), all the projections will look the same. Viewing large regions of the earth's surface, on the other hand, reveals dramatic differences between the projections.

---

**Azimuthal Equal Area:**   
![Azimuthal Equal Area](https://camo.githubusercontent.com/86bb20ee1a07786065c5c5da4beab503785d1b52/687474703a2f2f726f746174696e6770656e6775696e2e636f6d2f676c6f6265766965772f617a5f65715f61726561312e6a7067)  
Relative areas of land masses are correct. 

---

**Azimuthal Equidistant:**	
![Azimuthal Equidistant](https://camo.githubusercontent.com/ca7eb86b509a3b438b0b3ddce6d9e52b1c4aeb47/687474703a2f2f726f746174696e6770656e6775696e2e636f6d2f676c6f6265766965772f617a5f6571756964697374616e74312e6a7067)	 
Relative distances from the center point of the map are correct.

---

**Equirectangular:**	
![Equirectangular](https://camo.githubusercontent.com/37e120ffd63289d19c0690c610794797784850e7/687474703a2f2f726f746174696e6770656e6775696e2e636f6d2f676c6f6265766965772f6571756972656374312e6a7067)	 
The simplest projection. Also known as Plate Carée or Cylindrical Equidistant. Longitude is plotted on the X-axis; latitude is plotted on the Y-axis.

---

**Gnomonic:**	
![Gnomonic](https://camo.githubusercontent.com/b3cbd546ae9832728b1e65feba14860c1068fbee/687474703a2f2f726f746174696e6770656e6775696e2e636f6d2f676c6f6265766965772f676e6f6d6f6e6963312e6a7067)	 
All great circles (e.g. the equator, lines of longitude, the day/night terminator) are straight lines. Imagine a light source at the center of the earth projecting an image of the earth onto a plane. Distortions are extreme at the edges of the map. No more than one hemisphere can be seen at one time.

---

**Mercator:**	
![Mercator](https://camo.githubusercontent.com/1f137d8b248fa076c6870cc96c256b3eaf479fba/687474703a2f2f726f746174696e6770656e6775696e2e636f6d2f676c6f6265766965772f6d65726361746f72312e6a7067)  
Many world maps use this projection. Compass directions (loxodromes or rhumb lines) between locations are correct. Size distortions are extreme at the top and bottom of the map.

---

**Orthographic:**	
![Orthographic](https://camo.githubusercontent.com/917fa92fade1c7f368a11cd739fd04317b005915/687474703a2f2f726f746174696e6770656e6775696e2e636f6d2f676c6f6265766965772f6f7274686f67726170686963312e6a7067)	 
The earth as it would appear if viewed from an infinite distance. No more than one hemisphere can be viewed at one time.

---

**Perspective:**	
![Perspective](https://camo.githubusercontent.com/aad2146e49e2807a21c0458d1c820059412e45ef/687474703a2f2f726f746174696e6770656e6775696e2e636f6d2f676c6f6265766965772f7065727370656374697665312e6a7067)	 
The earth as it would appear if viewed from a finite distance. No more than one hemisphere can be viewed at one time.

---

**Sinusoidal:**	 
![Sinusoidal](https://camo.githubusercontent.com/9e1e572d25a30a8a1edf457bd6e54d256505722b/687474703a2f2f726f746174696e6770656e6775696e2e636f6d2f676c6f6265766965772f73696e75736f6964616c312e6a7067)	 
Relative areas of land masses are correct.

---

**Stereographic:**	
![Stereographic](https://camo.githubusercontent.com/b45d55e4721e1a1830896bd8f60e74b05fca7112/687474703a2f2f726f746174696e6770656e6775696e2e636f6d2f676c6f6265766965772f73746572656f67726170686963312e6a7067)	
An azimuthal projection that is conformal (see below) Size distortions become large at the edges.

---

### Attributes of projections

* **Conformal Projections:** The correct shapes of small features are preserved. In other words, shapes are not distorted. It is impossible for a projection to be both conformal and equal area. Examples: Mercator, Stereographic

* **Equal Area Projections:** Relative areas of landmasses and other features are preserved. In other words, sizes are not distorted. It is impossible for a projection to be both conformal and equal area. Examples: Sinusoidal, Azimuthal Equal Area

* **Azimuthal Projections:** Directions from the center point of the map are preserved. Examples: Azimuthal Equidistant, Azimuthal Equal Area, Perspective, Orthographic, Stereographic
# Art Conventions

***

1. Geen N-Gons
</div>
Meshes mogen absoluut GEEN n-gons hebben. Dit zorgt er namelijk voor dat er onnodige (en niet correcte) topology bij komt. Niet alleen is dit onhandig voor optimization, maar het heeft ook impact op het uv-wrappingsproces. Zorg er dus voor dat de model geen n-gons bevat voordat je het exporteert.
</div>

***


2. Poly Count
</div>
Voor kleine props is het maximum aantal tris 500. Grotere props (in onze game zijn dit bijvoorbeeld het bed en de stoel) hebben een maximum van 1.5k tris. 
De Yokai (bacteriën) mogen niet meer dan 1.1k tris hebben (het liefste hebben we ze zelfs onder de 1k tris). 
De main character en andere menselijke karakters hebben een max van 14k tris
</div>

***

3. Texturing
</div>
De grootte van alle texture maps moet 2048x2048 zijn. De uv’s moeten minimale uitrekking hebben en gebruik maken van alle ruimte die toegankelijk is. Voor elke asset moet zo veel mogelijk op 1 uv map, tenzij dit niet mogelijk is en impact heeft op de kwaliteit.
Textures moeten gemaakt worden in Substance Painter.

</div>

***

4. Naming Convention

WhatFile | Prefix
-- | -
Art | A_
UI | U_
Model | M_
Textures | T_
Animaties | ANI_

***

</div></b><!--EndFragment-->

5. Unlit Texturing
</div>
Alle textures moeten altijd unlit zijn. Dit is toe te passen in blender door de shader graph aan te passen. De nodes zijn: Image texture, mix color en material output.
De color van de image texture gaat in de A van de mix color. Mix color moet dan van mix naar mulitply gezet worden. Daarna gaat het result van de mix color in de surface van material output.

***

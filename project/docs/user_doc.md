A config file is provided as the first argument, in xml.
The format is as follows:

 - one image config,
 - multiple material definitions, 
 - multiple light definitions, 
 - multiple solid definitions, 
 - one camera definition.
 
Notes:
 - 3d vector is specified by three doubles separated by spaces, e. g. `position="0.4 1.5 -5.7"`.
 - Every material needs an id, and then the definition of a solid refers to its material by that id. 
 - Antialiasing is always done with a square grid of rays, so the 'antialiasing' number specifies 
    the side of the grid, i. e. specifying 'antialiasing="2"' means that every pixel will have 2x2=4 rays.
```
<configuration>
	<image_conf 
		width="[int]" 
		height="[int]" 
		filename="[string]"
    recursion_depth="[int]"
    antialiasing="[int]"
	/>

	<light 
		position="[double] [double] [double]" 
		color="[double] [double] [double]" 
		intensity="[double] [double] [double]"
	/>

	<phong_material 
		amb_coef="[double]" 
		dif_coef="[double]" 
		spec_coef="[double]" 
		spec_expo="[int]" 
		color="[double] [double] [double]" 
		id="[int]"
		refr_index="[double]"
		transparency="[double]"
	/>

	<orennayar_material 
		amb_coef="[double]" 
		roughness="[double]"
		dif_coef="[double]" 
		spec_coef="[double]" 
		color="[double] [double] [double]" 
		id="[int]"
		rms="[double]"
		refr_index="[double]"
		transparency="[double]"
	/>
	<sphere 
		centre="[double] [double] [double]" 
		radius="[double]" 
		material_id="[int]"
	/>

	<plane 
		normal="[double] [double] [double]" 
		d="[double]" 
		material_id="[int]"
	">

	<camera 
		position="[double] [double] [double]" 
		direction="[double] [double] [double]" 
		fov="[float]" 
		up="[double] [double] [double]" 
		background_color="[double] [double] [double]"
	/>
</configuration>
```

The values are not checked physical plausibility, so you can watch the equations break (for research purposes).

[Blinn-Phong](https://en.wikipedia.org/wiki/Blinn%E2%80%93Phong_reflection_model)
[Oren-Nayar](https://en.wikipedia.org/wiki/Oren%E2%80%93Nayar_reflectance_model)
[Beckmann distribution (for the specular peak in the Oren-Nayar brdf)](https://en.wikipedia.org/wiki/Specular_highlight#Beckmann_distribution)

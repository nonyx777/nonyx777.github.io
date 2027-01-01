---
layout: post
title: "Clouds"
excerpt: ""
date: 2026-09-05
---

Have you ever wondered how volumetric effects are rendered in video games? If you're in the early stages of your game-programming journey, they can be mysterious.
This post explains how they work, how to optimize them, and how to make them interactive in real-time without sacrificing performance. Sky: Children of the Light has been a major inspiration for this piece.

### Ray marching 3D textures
If you're reading this, there is a big chance you have used textures in one of your programs. And there is even a bigger chance that the textures are two dimensional. Meaning to sample color or any kind of information you used uv-coordinates. Now imagine 2D textures stacked together giving it depth, hence we end up with a 3D texture. For 3D textures we use uvw-coordinates, with w specifying the depth at which we're sampling. Recent hardwares have built-in ability to process 3D textures, performing trilinear interpolation for smoother results. By now it's clear on how to represent volumetric data, the natural following question should be -- How do we simulate it.  
That's where ray marching comes in to play. Ray marching is an algorithm of various uses, but in general it's used to construct intricate looking shapes, which would be difficult otherwise. It's usually associated with Signed Distance Fields (SDFs), but can also be used with depth data as we will see later.  
If you're familiar with ray tracing, which is shooting rays in order to sample data, you can imagine ray marching the same but stops to sample every amount of specified distance (could be dynamic or static) until it reaches its end. Remember how a 3D texture was defined earlier, if we bring that definition and combine it with our ray marching definition, we can then say -- It's possible to render a volumetric data by sampling the depth and computing the amount of light that comes in and goes out every step of the way starting from the moment the ray enters the volume container upto the point it exits.  
For simplicity purposes we assume the volume container is a unit cube. And the textures are stacked inside, if we sample for depth information anywhere inside the cube, we should get a smooth and valid number since our hardware assists us in the interpolation process.  

### How to create a 3D texture
Model or import a cloud model and make its size less than a unit cube inside the modelling software of your choice. Convert that mesh into a volume. Set the camera to orthographic mode and animate the start and end clip of the camera to render parts of the volumetric at a time. Make sure the first and last frames don't include any part of the volume. Set the rendered frames' resolutions to 256x256. After rendering the animation you'll end up with 64 frames containing parts of the volumetric cloud, except the first and last. Note that the the first and last couple of frames can be blank, but the first and last are mandatory if you want a cloud which doesn't look clipped.  
The next step is to put the frames into one single image as a spritesheet, it's also called an atlas texture. I did that using Gimp, which is a free image editing software, but again you can use any software to your liking. We want the atlas texture to be 2048x2048, the rendered images are 256x256, which results in a texture of 8x8 grid of the rendered frames. You can place the frames by hand, but instead of doing that I used a simple custom plugin that does that for me.  
Now this isn't a 3d texture yet, this is still a 2d texture which contains other images inside it. I'll be using specific terms from the Godot engine, but the concept applies in general. To convert it into a 3d texture, you can change the Texture2D into Texture3D in the import settings. You can also do it manually by writing a script that separates out each image from the atlas texture and put it inside an array of images, we then instantiate a 3d texture object by passing the array as one of the arguments along with other data such as volume width, height, and depth. 
![cloud texture]({{ '/assets/images/clouds/cloud_atlas_512.png'}}){: width="60%" .image-center }

### Volume rendering
We have seen how volumetric data is stored and covered the alogrithm we're going to use in order to display the volume data on screen. Rendering volumetric medium means we're going to deal with three lighting phenomenas, namely transmission, absorption, and shadowing. Our algorithm should simulate how much of the light that is passing through the participating medium is making it to the other side, it has to simulate how much of those light rays didn't make it out resulting in their absorption, and finally how much of those were occluded by the other parts of the volumetric medium. This implementation was taken from the book The Godot Shaders Bible, which they derived from a developer by the name DMville which he implemented on Unity for folks who prefer the engine.  
Since a lot is covered in the book, instead of repeating the same information I'll specifically explain how the algorithm works.  
```{python}
	for (int i = 0; i < NUM_STEPS; i++)
	{
		ray_origin += (ray_direction * STEP_SIZE);
		vec3 sampled_position = ray_origin + offset;
		float sample_density = texture(base_tex, sampled_position).r;
		density += sample_density;

		vec3 light_ray_origin = sampled_position;
		light_accumulation = 0.0;
		for (int j = 0; j < NUM_LIGHT_STEPS; j++)
		{
			light_ray_origin += (light_dir * LIGHT_STEP_SIZE);
			float light_density = texture(base_tex, light_ray_origin).r;
			light_accumulation += light_density;
		}

		float light_transmission = exp(-light_accumulation);
		float shadow = darkness * light_transmission * (1.0 - darkness);
		final_light += density * transmittance * shadow;
		transmittance *= exp(-density * light_absorb);
	}

	transmission = exp(-density);
```
A ray is emitted from the camera stepping one STEP_SIZE at a time, sampling the density value. At each step it shoots an additional ray, this time in the direction of the light source with it's origin being the sampled_position. The additional ray is for computing how much light that part of the volume receives. If that ray passes through a dense part of the volume, the light_transmission is lower. Having a strong light_transmission affects the area of volume in shadow, resulting in lit volumetric surface. This process continues until the main ray, the ray which was emmited from the camera takes its final step. At every iteration of this process, as the ray goes through the volume, the transmittance gradually decreases by the specified light_absorbtion value. Finally the overall transmission value is computed, it is inversly proportional to the density that was accumulated.  
All except transmission affect the final color the volume will have -- transmission directly affects the alpha of the pixel, meaning the transparency of the volume.  
This is the main meat of volumetric rendering, with this simple algorithm you can render participating mediums such as clouds.  
For the sake of simplicity I said that the ray is emitted from the camera, although it's a valid way of doing it, in our case (rasterized graphics) it's rather inefficient and unnecessary. For that reason the emitting points would be the visible fragments of the volume container (Cube). Since the majority of the algorithm takes place inside the world-space, we must convert the fragments from view-space to world-space. And we do that by multiplying the fragment by the inverse of the VIEW matrix. That guarentees that each ray starts from the container and the algorithm doesn't waste any compute resource.  
The last performance improvement we're going to implement is regarding ray lifetime. We ought to cut short the lives of the rays that are no longer inside the cube. That alone brings us a significant performance boost. That is done through a simple ray-box intersection algorithm. In doing so, we fix an issue -- an artifact that appears because the rays go to distances that they shouldn't, and also because we set our 3D texture to not repeat in our shader. By constraining our rays to the container we avoid such artifacts.  
```{python}
	//ray entry and exit..................................
	float x_min = -0.5;
	float y_min = -0.5;
	float z_min = -0.5;
	float x_max = 0.5;
	float y_max = 0.5;
	float z_max = 0.5;
	
	vec3 xyz_min = vec3(x_min, y_min, z_min);
	vec3 t_xyz1 = (xyz_min - ray_origin) / ray_direction;
	vec3 xyz_max = vec3(x_max, y_max, z_max);
	vec3 t_xyz2 = (xyz_max - ray_origin) / ray_direction;
	
	vec3 t_xyz_enter = min(t_xyz1, t_xyz2);
	vec3 t_xyz_exit = max(t_xyz1, t_xyz2);
	
	float t_enter = max(t_xyz_enter.x, max(t_xyz_enter.y, t_xyz_enter.z));
	float t_exit = min(t_xyz_exit.x, min(t_xyz_exit.y, t_xyz_exit.z));
	
	//.......................................................
	
	float t_current = t_enter;
	for (int i = 0; t_current < t_exit; i++)
	{
		ray_origin += (ray_direction * STEP_SIZE);
		vec3 sampled_position = ray_origin + offset;
		float sample_density = texture(base_tex, sampled_position).r;
		density += sample_density;

		vec3 light_ray_origin = sampled_position;
		light_accumulation = 0.0;
		for (int j = 0; j < NUM_LIGHT_STEPS; j++)
		{
			light_ray_origin += (light_dir * LIGHT_STEP_SIZE);
			float light_density = texture(base_tex, light_ray_origin).r;
			light_accumulation += light_density;
		}

		float light_transmission = exp(-light_accumulation);
		float shadow = darkness * light_transmission * (1.0 - darkness);
		final_light += density * transmittance * shadow;
		transmittance *= exp(-density * light_absorb);
		
		t_current += STEP_SIZE;
	}

	transmission = exp(-density);
```
![cloud with artifact]({{ '/assets/images/clouds/cloud_with_artifact.png'}}){: width="100%" .image-center }
![cloud without artifact]({{ '/assets/images/clouds/cloud_without_artifact.png'}}){: width="100%" .image-center }
### Interactable volumes
Interaction is all about modifying the sampled denisty values of the volume. We won't be touching the original volume's 3D texture, but create our on buffer (3D texure in this case) to then multiply with when sampling the density value inside the fragment shader.  
For that we need another 3D texture that behaves as a mask which will hold information regarding how much density is available. That Mask buffer will be created on the cpu -- on the global rendering device, so it can be shared and accessed across shaders, and once transfered to the gpu we don't engage with it on the CPU, except to free its memory when it's no longer of use.  
After creating the texture we need to create and setup our compute shader, we bind the mask 3D texture to it as an image buffer and also a uniform buffer that holds the position of the object which will interact with the volume. And finally we assign the texture to the volume container's material.  
Having done that, we're now set to dispatch the compute shader, we're going to do that inside the process function. We specify our gpu's work-group dimension along with the number of invocations inside each work-group. You need to be wary of how much invocations per work-group your device can handle, if not you're program will crash without any warning or error. My machine is pretty lightweight, it's an MX450 gpu, so It can only manage 1024 invocations.
I decided to divide each axis of the $64^3$ image buffer by 8, which results in 64 work-groups total, each having 512 invocations.  
Initially the mask buffer will be filled by 1s. But then we compare the distance between the object and a voxel, if it's less than a certain thershold that mask voxel will be set to 0.  
That brings us to the end of our compute shader pass. Now in the fragment shader we're only going to add a few couple lines of code. If you remember we emitted two rays in two different directions in the ray marching function. One through the volume container in the direction straight from the camera, and the other towards the light source at every step. At each ray emission we sample the density value, all we need to do is multiply the sampled mask value to the density. That way for the first ray it dictates the amount of density, and for the second one it controls how much light reaches that point. If the mask value is 0, then there is a hole at that point, resulting in low volume density, hence having more light reaching it.  
```{python}
layout(local_size_x = 8, local_size_y = 8, local_size_z = 8) in;
layout(set = 0, binding = 0, rgba8) uniform restrict writeonly image3D output_image;
layout(set = 0, binding = 1) uniform Params {
    float x_position;
    float y_position;
    float z_position;
    float init_gpu_tex_once;
} params;

void main() {
    ivec3 size = imageSize(output_image);
    ivec3 pixel = ivec3(gl_GlobalInvocationID.xyz);

    if (any(greaterThanEqual(pixel, size))){
        return;
    }

    vec3 volume_position = (vec3(pixel) + vec3(0.5)) / vec3(size) - vec3(0.5);
    vec3 sphere_position = vec3(params.x_position, params.y_position, params.z_position);

    if (params.init_gpu_tex_once < 0.5){
        imageStore(output_image, pixel, vec4(1.0));
    }

    if (distance(volume_position, sphere_position) <= 0.4){
        imageStore(output_image, pixel, vec4(0.0));
    }
}
```
Compute Shader Code

```{python}
ray_origin += (ray_direction * STEP_SIZE);
vec3 sampled_position = ray_origin + offset;
float sample_density = texture(base_tex, sampled_position).r;
float sample_mask = texture(hole_texture, sampled_position).r; // Modifies the amount of density at that point
density += sample_density * sample_mask;

vec3 light_ray_origin = sampled_position;
light_accumulation = 0.0;
for (int j = 0; j < NUM_LIGHT_STEPS; j++)
{
	light_ray_origin += (light_dir * LIGHT_STEP_SIZE);
	float light_density = texture(base_tex, light_ray_origin).r;
	float light_mask = texture(hole_texture, light_ray_origin).r; // Modifies the amount of light reaching it
	light_accumulation += light_density * light_mask;
}

float light_transmission = exp(-light_accumulation);
float shadow = darkness * light_transmission * (1.0 - darkness);
final_light += density * transmittance * shadow;
transmittance *= exp(-density * light_absorb);
```
Fragment Shader Code (inside the ray marching function)  

### Bluring the border
Parts of the volume which came in contact with the sphere should now disappear, however it abruptly transitions to the hole. That is not something we want in this case, the density should blend smoothly with its neighbors. For that we're going to need a second compute shader pass. It's job will only consist of one thing, to average every voxel's density value across its neighbors.  
Averaging inside a compute shader requires to have two buffers, because we don't want to read from it while at the same time writing on it. For that we'll use something known as ping-pong buffers. As you might have guessed from the name, we exchange the buffer that's read from and written on on every compute dispatch, that way we can avoid a data race.  
Ping-pong buffers can be implemented by utilizing sets. A set in compute shaders is used to organize buffers, those buffers are bound to a set. For instance let's say we have two buffers, buffer A and buffer B. And we have two sets as well. On the first set, buffer A has a binding index of 0 and buffer B has 1. On the second set, buffer A and B have binding indices of 1 and 0 respectively. The compute shader has no knowledge of the buffer, but of where to find it and what type to expect. So we can switch out one set for the other and change where our shader writes and reads from.  
We also have to implement the ping-pong buffer for the first compute pass as well. The hole compute pass deals with a buffer which is later used as a mask inside the fragment shader. Even though it clearly needs a single buffer to operate, having to share a buffer with the blur compute pass necessitates for it to have two. First pass writes on A, second pass reads from A and writes on B, on the next frame the first pass writes on B, which the second pass will read from. Since the sets and bindings are created and performed once, switching between them is cheap.  
```{python}
func create_compute_resources() -> void:
	var hole_shader_file: RDShaderFile = load("res://Clouds/compute_hole.glsl")
	hole_compute_shader = rd.shader_create_from_spirv(hole_shader_file.get_spirv())
	hole_compute_pipeline = rd.compute_pipeline_create(hole_compute_shader)
	
	var blur_shader_file: RDShaderFile = load("res://Clouds/compute_blur.glsl")
	blur_compute_shader = rd.shader_create_from_spirv(blur_shader_file.get_spirv())
	blur_compute_pipeline = rd.compute_pipeline_create(blur_compute_shader)
	
	# Small uniform buffer containing the sphere position.
	params_buffer = rd.uniform_buffer_create(16, PackedFloat32Array([0.0, 0.0, 0.0, 0.0]).to_byte_array())
	
	hole_uniform_sets.append(hole_create_set(read_texture_rid, write_texture_rid))
	hole_uniform_sets.append(hole_create_set(write_texture_rid, read_texture_rid))
	
	blur_uniform_sets.append(blur_create_set(write_texture_rid, read_texture_rid))
	blur_uniform_sets.append(blur_create_set(read_texture_rid, write_texture_rid))
```
```{python}
var compute_list := rd.compute_list_begin()

rd.compute_list_bind_compute_pipeline(compute_list, hole_compute_pipeline)
rd.compute_list_bind_uniform_set(compute_list, hole_uniform_sets[current_set], 0)
rd.compute_list_dispatch(
	compute_list,
	ceili(TEXTURE_WIDTH / float(WORKGROUP_SIZE)),
	ceili(TEXTURE_HEIGHT / float(WORKGROUP_SIZE)),
	ceili(TEXTURE_DEPTH / float(WORKGROUP_SIZE))
)
rd.compute_list_add_barrier(compute_list)

rd.compute_list_bind_compute_pipeline(compute_list, blur_compute_pipeline)
rd.compute_list_bind_uniform_set(compute_list, blur_uniform_sets[current_set], 0)
rd.compute_list_dispatch(
	compute_list,
	ceili(TEXTURE_WIDTH / float(WORKGROUP_SIZE)),
	ceili(TEXTURE_HEIGHT / float(WORKGROUP_SIZE)),
	ceili(TEXTURE_DEPTH / float(WORKGROUP_SIZE))
)

rd.compute_list_end()
```
```{python}
#[compute]

#version 450

// maxComputeWorkGroupInvocations limit of 1024.
layout(local_size_x = 8, local_size_y = 8, local_size_z = 8) in;
layout(set = 0, binding = 0, r32f) uniform readonly image3D input_image;
layout(set = 0, binding = 1, r32f) uniform writeonly image3D output_image;

const ivec3 offsets[7] = ivec3[7](
    ivec3( 0, 0, 0),
    ivec3( 1, 0, 0), ivec3(-1, 0, 0),
    ivec3( 0, 1, 0), ivec3( 0,-1, 0),
    ivec3( 0, 0, 1), ivec3( 0, 0,-1)
);
const float weights[7] = float[7](
    0.4,
    0.1, 0.1,
    0.1, 0.1,
    0.1, 0.1
);

float sampleSafe(ivec3 p, ivec3 s) {
    ivec3 neighbor = clamp(p, ivec3(0), s - 1);
    return imageLoad(input_image, neighbor).r;
}

void main() {
    ivec3 size = imageSize(input_image);
    ivec3 pixel = ivec3(gl_GlobalInvocationID.xyz);

    if (any(greaterThanEqual(pixel, size))){
        return;
    }

    float blurred_density = 0.0;

    for (int i = 0; i < 7; i++){
        float d = sampleSafe(pixel + offsets[i], size);
        blurred_density += d * weights[i];
    }

    imageStore(output_image, pixel, vec4(blurred_density, 0.0, 0.0, 1.0));
}
```
![cloud texture]({{ '/assets/images/clouds/interactive_cloud.gif'}}){: width="100%" .image-center }  

### Scaling with noise 
Now that we have put together the scaffold for volumetric rendering, we will start to work on expanding it to a bank of clouds. Fortunately, godot provides noise textures that can be flexibly adjusted to our liking. We have to ensure the texture seamlessly repeats to give the illusion of organic infiniteness.  
We also now have to adjust the scale of the volume container, we have to make it flat, greatly reduces the y-axis scale compared to x and z. This means we don't just sample density using the fragment's world position -- the volume container is no longer a unit cube. If for instance the scale of the container is 3 units large on the x and z axis, when sampling from a texture we have to divide the world position by 3.  
One thing you will easily notice when you use a repeating noise texture, is that the parts at the surface are dark. This is caused by what are called phantom clouds. The light ray is sampling density which is not visible on screen. To avoid such artifacts, we must limit the light ray to the container.  
We divide the distance of the box exit from the sample point by the number of light steps. This gives us a step at which the light ray traverses the volume, avoiding going out of bounds.  
One last thing we introduce is, density scale. The raw sampled density is not thick enough to render a satisfying result. Therefore we multiply every sample with density_scale.
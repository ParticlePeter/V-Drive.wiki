Fighting vulkan's verbosity

Welcome to the V-Drive wiki!

Beginning with some Notes:

API-Concept:
Meta structures which hold required vulkan info and other data for resource creation and the resources themselves.
With functions, taking a ref to a particular meta struct as first parameter object methods are faked with UFCS. The same ref to that struct is returned and function chaining for editing and constructing is possible.
Each meta struct must be initialized with a vulkan (state) struct, which (currently) holds VkInstance, Vk(Physical)Device (and its Memory Properties) one graphic queue and one compute queue.
Meta struct this is NOT disabled so that the vulkan state struct can be passed in at a different place and time than at construction, but to function at all, first thing MUST be to pass in the vulkan state struct.
Meta structs have an opCall taking ref of vulkan state struct and returning a ref to itself.
`
Meta_Struct meta( vulkan_state );        // also possible: Meta_Struct meta = vulkan_state )`
// or
Meta_Struct meta;                        // initialization can be delayed
meta( vulkan_state );                    // also possible: meta = vulkan_state; // but function chaining would not work! )
`

createMetaStruct functions exist if (a part of, see bellow) the meta struct can be completely initialized and vulkan resources created. First parameter then would be a vulkan state struct, and function returns the meta struct.

initMetaStruct function works similar, but takes a ref to a meta struct (pre-initialized with vulkan state struct!) as first argument. A ref to the meta struct is returned.
Different functions to different meta structs exist and are all aliased with create.

Several meta struct specific functions exist to edit vulkan info data before resource construction. All these functions take the ref meta struct as first argument and return a ref of it, so that function chaining is possible.
construct function exists to actually create the vulkan resources from the edited data, e.g. see module pipeline.

destroyResources functions exist to destroy the vulkan resources in the meta structs. Struct destructor is not used to enable precise control when the resources are destroyed. Moreover to avoid resource destruction when (a copy of) a meta struct goes out of scope. Some resources must be destroyed explicitly, as they can be shared. Struct pipleine has shader modules and a destroyShaderModules function as these modules can be shared with different pipelines.   

Example Meta_Image:
The Meta_Image Struct groups a VkImage and CreatInfo, VkImageView and -CreateInfo as well as owned memory or a pointer to shared memory. To be able to create an VkImageView, the VkImage must be bound to some VkMemory and to be able to create and bind the memory the VkImage must exist first.
`
Meta_Image image;
image( vulkan_state )
  .create( format, extent, usage, sample_count )    // simple 2D image with 1 mip map and 1 layer, overloads exist
  .createMemory( memory_property_flags )            // creates a owned, not shared memory object
  .createView( image_subresource_range );           // mimics the underlying image as close as possible
`

At the end of usage:
`
image.destroyResources;
`   

## libimg structures
#### Image
* dword **Checksum** - ?, Width ROL 16) OR Height) XOR Data[0] ignored so far
* dword **Width** - image width in pixels
* dword **Height** - image height in pixels
* dword **Next** - pointer to next image, may used in linked lists (?)
* dword **Previous** - pointer to previous image, may used in linked lists (?)
* dword **Type** - image type, one of Image.bppN
* dword **Data** - image bytes
* dword **Palette** - ?, used iff Type eq Image.bpp1, Image.bpp2, Image.bpp4 or Image.bpp8i
* dword **Extended** - ?
* dword **Flags** - ?, bitfield
* dword **Delay** - ?, used iff Image.IsAnimated is set in Flags

## libimg functions

#### `lib_init`
Library entry point (called after library load)
* eax - pointer to memory allocation routine
* ebx - pointer to memory freeing routine
* ecx - pointer to memory reallocation routine
* edx - pointer to library loading routine
* **Returns:** eax - 1 (fail) / 0 (ok) (library initialization result)

#### `img_from_file (dword _filename)`
Load file from disk and decode it   
* _filename - file name as passed to libio 
* **Returns:** eax - pointer to image or 0 if fail

#### `img_to_rgb2 (dword _img, dword _out)`
Decodes image data into RGB triplets and stores them where **_out** points to
* _img - pointer to source image
* _out - where to store RGB triplets
* **Returns:** none

.....TODO.....

#### `img.decode (dword _data, dword _length, dword _options)`
Decodes loaded into memory graphic file
* _data - pointer to file in memory
* _length - size in bytes of memory area pointed to by **_data**
* _options - pointer to the structure (TODO what structure) of additional options or 0 for default
* **Returns:** eax - pointer to image or 0 if fail   
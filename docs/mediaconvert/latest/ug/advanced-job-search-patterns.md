

# Pattern matching

The input file filter supports partial filename pattern matching, which allows you to search for jobs based on filename patterns rather than exact filename matches. This capability is particularly useful when you organize your content using consistent naming conventions or when you need to locate jobs associated with specific projects or content series. Pattern matching is not case sensitive.

Common pattern matching scenarios include:

**String matching**  
Use patterns like `project` to find all files that contain "project" anywhere in the filename.  
For example, `episode` would match files named "episode\_01.mp4", "episode\_02\_final.mov", and "special\_episode.mkv".

**Filename matching**  
Use patterns like `input_filename.mxf` to search for a specific file.  
Note that this would also returns results for similarly named files, like "copy - input\_filename.mxf"

**Suffix matching**  
Use patterns like `.mp4` to find all files with a specific file extension.  
For example, `.mov` would match files like "example.mov" and "trailer.mov".
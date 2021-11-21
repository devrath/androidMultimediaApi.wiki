## Process Involved
1. Head the file using the `media extractor`.
2. Now what you have read, pass it into a `media decoder` as input.
3. Next allow the output of the `decoder` to render into a surface.
4. The surface is also the shared input of the `media encoder`.
5. The `surface` is created during the setup of the `encoder` and shared with the `decoder`.

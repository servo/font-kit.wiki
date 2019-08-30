No, unless you are using bilevel (black and white) rendering. You just need to use FreeType to
apply the hinting instructions first before handing the resulting outlines off to a vector
rasterizer like Pathfinder. (Bilevel rendering is more complex because of features like dropout
control which require integration with the rasterizer. Fortunately, it's not used much anymore.)
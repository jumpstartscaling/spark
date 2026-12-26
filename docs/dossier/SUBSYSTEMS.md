# Subsystem traces  /  spark

## Wrap the default FastAPI application lifecycle

Enter the application’s configured lifespan before yielding control to FastAPI.

[Source at line 18](https://github.com/jumpstartscaling/spark/blob/22d3be5f7ac2ee6ae6dc8221cae96db90b39d3c6/src/app/main.py#L18-L18) · [Machine evidence](https://github.com/jumpstartscaling/spark/blob/22d3be5f7ac2ee6ae6dc8221cae96db90b39d3c6/src/app/main.py#L21) · [Explanation basis](https://github.com/jumpstartscaling/spark/blob/22d3be5f7ac2ee6ae6dc8221cae96db90b39d3c6/src/app/main.py#L27)

The wrapper enters default_lifespan(app) as an async context and yields inside it.

The source establishes a candidate operation. Its running consumer and revision have not been verified.


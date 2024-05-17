# Architecture

## High Level Design

The Ray Tracer is designed to be modular and extensible. The main components of the Ray Tracer are the Lights, Materials, Primitives, Renderers, and the Scene. The Scene is the main container for the Lights and Primitives. The Renderers are responsible for rendering the Scene.

```mermaid
graph LR;
    Core <--> LibLoader;
    Core <--> FileParsing;
    Core --> RayCalculation;

    subgraph Parser
        FileParsing <--> Factory;
        Factory <--> lib_lights*.so;
        Factory <--> lib_render*.so;
        Factory <--> lib_primitives*.so;
        Factory <--> lib_materials*.so;
        FileParsing <--> Builder
    end

    subgraph Loader
        LibLoader <--> DLLoader;
    end

    subgraph Render
        RayCalculation --> PluginRendering;
        PluginRendering --> RenderedOutput;
    end
```

## Class Diagram

````mermaid
classDiagram
    class ILight {
        <<interface>>
        +setType(type: string)
        +setOrigin(x: double, y: double, z: double)
        +setColor(x: double, y: double, z: double)
        +setIntensity(intensity: double)
        +setPosition(x: double, y: double, z: double)
        +setDirection(x: double, y: double, z: double)
        +getType(): string
        +getOrigin(): Point3D
        +getColor(): Vector3D
        +getPosition(): Point3D
        +getIntensity(): double
        +getDirection(): Vector3D
        +computeLights(color: Vector3D, ray: Ray, hit: RayHit, primitives: vector<RayTracer::Primitives::IPrimitive*>): Vector3D
    }
    class ALight {
        +_type: std::string
        +_origin: Point3D
        +_color: Vector3D
        +_position: Point3D
        +_intensity: double
        +_direction: Vector3D
        +setType(type: string)
        +setOrigin(x: double, y: double, z: double)
        +setColor(x: double, y: double, z: double)
        +setIntensity(intensity: double)
        +setPosition(x: double, y: double, z: double)
        +setDirection(x: double, y: double, z: double)
        +getType(): string
        +getOrigin(): Point3D
        +getColor(): Vector3D
        +getPosition(): Point3D
        +getIntensity(): double
        +getDirection(): Vector3D
        +computeLights(color: Vector3D, ray: Ray, hit: RayHit, primitives: vector<RayTracer::Primitives::IPrimitive*>): Vector3D
    }
    class IMaterial {
        +~IMaterial()
        +setColor(r: double, g: double, b: double)
        +setName(name: string)
        +getColor(ray: Ray, hit: RayHit): Vector3D
        +getColor(): Vector3D
        +getName(): string
        +scatter(ray: Ray, hit: RayHit, scatter: Scatter): bool
    }
    class AMaterial {
        +_color: Vector3D
        +_name: std::string
        +setColor(r: double, g: double, b: double)
        +setName(name: string)
        +getColor(ray: Ray, hit: RayHit): Vector3D
        +getColor(): Vector3D
        +getName(): string
        +scatter(ray: Ray, hit: RayHit, scatter: Scatter): bool
    }

    class IPrimitive {
        <<interface>>
        +setType(type: string): void
        +setOrigin(x: double, y: double, z: double): void
        +setRotation(x: double, y: double, z: double): void
        +setRadius(radius: double): void
        +setAxis(axis: RayTracer::Primitives::Axis): void
        +setMaterial(material: std::shared_ptr<RayTracer::Materials::IMaterial>): void
        +setHeight(height: double): void
        +setWidth(width: double): void
        +getType(): string
        +getOrigin(): Point3D
        +getRotation(): Point3D
        +getRadius(): double
        +getAxis(): RayTracer::Primitives::Axis
        +getMaterial(): std::shared_ptr<RayTracer::Materials::IMaterial>
        +getHeight(): double
        +getWidth(): double
        +hit(ray: Ray, hit: RayHit): bool
    }
    class APrimitive {
        +_type: std::string
        +_origin: Point3D
        +_rotation: Point3D
        +_radius: double
        +_axis: RayTracer::Primitives::Axis
        +_material: std::shared_ptr<RayTracer::Materials::IMaterial>
        +_height: double
        +_width: double
        +setType(type: string): void
        +setOrigin(x: double, y: double, z: double): void
        +setRotation(x: double, y: double, z: double): void
        +setRadius(radius: double): void
        +setAxis(axis: RayTracer::Primitives::Axis): void
        +setMaterial(material: std::shared_ptr<RayTracer::Materials::IMaterial>): void
        +setHeight(height: double): void
        +setWidth(width: double): void
        +getType(): string
        +getOrigin(): Point3D
        +getRotation(): Point3D
        +getRadius(): double
        +getAxis(): RayTracer::Primitives::Axis
        +getMaterial(): std::shared_ptr<RayTracer::Materials::IMaterial>
        +getHeight(): double
        +getWidth(): double
        +hit(ray: Ray, hit: RayHit): bool
    }

    class IRender {
        <<interface>>
        +render(Scene &Scene): void
        +setFilename(filename: string): void
        +setMaxDepth(maxDepth: int): void
        +setSamples(samples: int): void
        +getMaxDepth(): int
        +getSamples(): int
    }

    class ARender {
        +_filename: std::string
        +_maxDepth: int
        +_samples: int
        +setFilename(filename: string): void
        +setMaxDepth(maxDepth: int): void
        +setSamples(samples: int): void
        +getMaxDepth(): int
        +getSamples(): int
    }

    class LibLoader {
        + loadPlugins(): void
        + getLightFactory(): Factory<RayTracer::Lights::ILight>
        + getPrimitiveFactory(): Factory<RayTracer::Primitives::IPrimitive>
        + getRenderFactory(): Factory<RayTracer::Render::IRender>
        + getMaterialFactory(): Factory<RayTracer::Materials::IMaterial>
        + loadPlugin<T>(factory: Factory<T>, path: string): void
        - _lightFactory: Factory<RayTracer::Lights::ILight>
        - _primitiveFactory: Factory<RayTracer::Primitives::IPrimitive>
        - _renderFactory: Factory<RayTracer::Render::IRender>
        - _materialFactory: Factory<RayTracer::Materials::IMaterial>
    }

    class Factory {
        + create(type: string): unique_ptr<T>
        + addPlugin(type: string, plugin: unique_ptr<DLLoader<T>>): void
        - _plugins: map<string, unique_ptr<DLLoader<T>>>
    }

    class PluginType {
        <<enum>>
        LIGHT
        MATERIAL
        PRIMITIVE
        RENDER
        UNDEFINED
    }

    class Parser {
        +Parser(filename: const char*, loader: LibLoader)
        +parse(): void
        +parseCamera(setting: libconfig::Setting): void
        +parseLights(setting: libconfig::Setting): void
        +parseLight(setting: libconfig::Setting): void
        +parsePrimitives(setting: libconfig::Setting): void
        +parsePrimitive(setting: libconfig::Setting): void
        +parseRender(setting: libconfig::Setting): void
        +parseMaterials(setting: libconfig::Setting): void
        +parseMaterial(setting: libconfig::Setting): void
        +getScene(): unique_ptr<Scene>
        +getRender(): unique_ptr<Render::IRender>
        -_filename: const char*
        -_libLoader: LibLoader
        -_scene: unique_ptr<Scene>
        -_cfg: libconfig::Config
        -_render: unique_ptr<Render::IRender>
        -_materialFactory: map<string, shared_ptr<Materials::IMaterial>>
        -parseDouble(setting: libconfig::Setting): double
    }

    class Scene {
        +Scene()
        +addPrimitive(primitive: unique_ptr<Primitives::IPrimitive>): void
        +addLight(light: unique_ptr<Lights::ILight>): void
        +setCamera(camera: unique_ptr<Camera>): void
        +getPrimitives(): vector<unique_ptr<Primitives::IPrimitive>>
        +getLights(): vector<unique_ptr<Lights::ILight>>
        +getCamera(): unique_ptr<Camera>
        -_primitives: vector<unique_ptr<Primitives::IPrimitive>>
        -_lights: vector<unique_ptr<Lights::ILight>>
        -_camera: unique_ptr<Camera>
    }

    class DLLoader {
        -const std::string &_path
        -void *_handle
        -std::unique_ptr<T> (*_instance)(void)
        +DLLoader(path: const std::string &)
        +~DLLoader()
        +loadInstance(entryPoint: const std::string &)
        +getInstance(): std::unique_ptr<T>
    }

    class Point3D {
        -double _x
        -double _y
        -double _z
        +Point3D()
        +~Point3D()
        +Point3D(x: double, y: double, z: double)
        +Point3D(const Point3D& other)
        +Point3D(Point3D&& other)
        +Point3D& operator=(const Point3D& other)
        +Point3D& operator=(Point3D&& other)
        +Point3D operator+(const Vector3D& vec) const
        +Vector3D operator-(const Point3D& other) const
        +Point3D operator-(const Vector3D& vec) const
        +Point3D& operator+=(const Vector3D& vec)
    }
    class Vector3D {
        -double _x
        -double _y
        -double _z
        +Vector3D()
        +~Vector3D()
        +Vector3D(x: double, y: double, z: double)
        +Vector3D(const Vector3D& other)
        +Vector3D(Vector3D&& other)
        +Vector3D& operator=(const Vector3D& other)
        +Vector3D& operator=(Vector3D&& other)
        +double length() const
        +double dot(const Vector3D& other) const
        +double lengthSquared() const
        +Vector3D operator+(const Vector3D& other) const
        +Vector3D& operator+=(const Vector3D& other)
        +Vector3D operator-(const Vector3D& other) const
        +Vector3D& operator-=(const Vector3D& other)
        +Vector3D operator*(double scalar) const
        +Vector3D& operator*=(double scalar)
        +Vector3D operator/(double scalar) const
        +Vector3D& operator/=(double scalar)
        +Vector3D operator*(const Vector3D& other) const
        +Vector3D operator-() const
        +void normalize()
        +Vector3D getNormalized() const
        +Vector3D cross(const Vector3D& other) const
        +void clamp(double min, double max)
    }

    class Rectangle3D {
        -Point3D _origin
        -Vector3D _bottom_side
        -Vector3D _right_side
        +Rectangle3D()
        +~Rectangle3D()
        +Rectangle3D(origin: const Point3D&, bottom_side: const Vector3D&, left_side: const Vector3D&)
        +Point3D pointAt(u: double, v: double) const
    }

    class Ray {
        -Point3D _origin
        -Vector3D _direction
        +Ray()
        +~Ray()
        +Ray(origin: const Point3D&, direction: const Vector3D&)
        +Ray(const Ray& other)
        +Ray(Ray&& other)
        +Ray& operator=(const Ray& other)
        +Ray& operator=(Ray&& other)
        +Point3D getPointAt(distance: double) const
        +Point3D getOrigin() const
        +Vector3D getDirection() const
    }

    class Camera {
        -Point3D _origin
        -Rectangle3D _screen
        -Point3D _resolution
        -Point3D _rotation
        -double _fov
        +Camera(origin: Point3D, resolution: Point3D)
        +~Camera()
        +void setResolution(x: int, y: int)
        +void setOrigin(x: double, y: double, z: double)
        +void setRotation(x: double, y: double, z: double)
        +void setFov(fov: double)
        +Point3D getResolution() const
        +Point3D getOrigin() const
        +Point3D getRotation() const
        +double getFov() const
        +Ray generateRay(u: double, v: double) const
    }

    class Exception {
        -std::string _message
        +Exception(message: const std::string &)
        +what(): const char*
    }

    AMaterial --|> IMaterial
    ALight --|> ILight
    APrimitive --|> IPrimitive
    ARender --|> IRender

    LibLoader --> PluginType
    Factory --> DLLoader
    LibLoader --> Factory

    Parser --> LibLoader
    Parser --> Scene
    Parser --> IRender
    Parser --> IMaterial
    Parser --> IPrimitive
    Parser --> ILight

    Scene --> IPrimitive
    Scene --> ILight
    Scene --> Camera

    DLLoader --> IMaterial
    DLLoader --> IPrimitive
    DLLoader --> ILight
    DLLoader --> IRender

    Point3D --> Vector3D
    Vector3D --> Point3D
    Rectangle3D --> Point3D
    Rectangle3D --> Vector3D
    Ray --> Point3D
    Ray --> Vector3D
    Camera --> Point3D
    Camera --> Rectangle3D
```
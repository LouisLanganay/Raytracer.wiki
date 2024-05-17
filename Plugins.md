# Plugins

The raytracer project use a system of plugins to add new features to the program.  
There are four types of plugins:
- **Primitives**: Add new primitives to the scene.
- **Lights**: Add new lights to the scene.
- **Materials**: Add new materials to the scene.
- **Renderers**: Add new renderers to the program.

> [!NOTE]
> Plugins are loaded at runtime, so you can add new plugins without recompiling the program.
> `.so` files need to be in the `/plugins` directory to be loaded by the program.

## Entry points

To create a plugin, you need to create a shared library that exports a function with the following
entry points:

```cpp
    extern "C" std::unique_ptr<I...........> getEntryPoint()
    {
        return std::make_unique<.......>(); // The plugin class
    }

    extern "C" std::unique_ptr<PluginType> getTypePoint()
    {
        return std::make_unique<PluginType>(PluginType::........); // The type of the plugin
    }

    extern "C" std::unique_ptr<std::string> getNamePoint()
    {
        return std::make_unique<std::string>("........."); // The name of the plugin used in the scene file (.cfg)
    }
```

> [!CAUTION]
> All of the plugins must have these three functions to be loaded by the program.

### Plugin types

The `PluginType` enum is used to determine the type of the plugin.

```cpp
enum class PluginType {
    PRIMITIVE,
    LIGHT,
    MATERIAL,
    RENDER
};
```

## Build a plugin

To build a plugin, you need to create a shared library.
Use `-shared`, `-ldl` and `-fPIC` flags to compile the shared library.

## Abstract classes

All plugins must heritate from an abstract class to be loaded by the program.

> [!TIP]
> Each abstract class has methods to set and get the properties of the plugin. You don't need to implement these methods in your plugin.

### APrimitive

All primitives must heritate from the `APrimitive` class and implement the `hit` function.  

```cpp
class APrimitive : public IPrimitive {
    public:
        virtual ~APrimitive() = default;

        void setType(const std::string &type) override;
        void setOrigin(double x, double y, double z) override;
        void setRotation(double x, double y, double z) override;
        void setRadius(double radius) override;
        void setAxis(RayTracer::Primitives::Axis axis) override;
        void setMaterial(const std::shared_ptr<RayTracer::Materials::IMaterial> &material) override;
        void setHeight(double height) override;
        void setWidth(double width) override;

        std::string getType() const override;
        Point3D getOrigin() const override;
        Point3D getRotation() const override;
        double getRadius() const override;
        RayTracer::Primitives::Axis getAxis() const override;
        std::shared_ptr<RayTracer::Materials::IMaterial> getMaterial() const override;
        double getHeight() const override;
        double getWidth() const override;

        virtual bool hit(const Ray& ray, RayHit& hit) const = 0;
    protected:
        std::string _type;
        Point3D _origin;
        Point3D _rotation;
        double _radius;
        Axis _axis;
        std::shared_ptr<RayTracer::Materials::IMaterial> _material;
        double _height;
        double _width;
    private:
};
```

### ALight

All lights must heritate from the `ALight` class and implement the `computeLights` function.  

```cpp
class ALight : public ILight {
    public:
        ~ALight() override = default;

        void setType(const std::string &type) override;
        void setOrigin(double x, double y, double z) override;
        void setColor(double x, double y, double z) override;
        void setIntensity(double intensity) override;
        void setPosition(double x, double y, double z) override;
        void setDirection(double x, double y, double z) override;

        std::string getType() const override;
        Point3D getOrigin() const override;
        Vector3D getColor() const override;
        Point3D getPosition() const override;
        double getIntensity() const override;
        Vector3D getDirection() const override;

        virtual Vector3D computeLights(
            Vector3D color,
            const Ray &ray,
            const RayHit &hit,
            const std::vector<RayTracer::Primitives::IPrimitive *> &primitives
        ) const = 0;

    protected:
        std::string _type;
        Point3D _origin;
        Vector3D _color;
        Point3D _position;
        double _intensity;
        Vector3D _direction;
    private:
};
```

### AMaterial

All materials must heritate from the `AMaterial` class and implement the `scatter` function.  

```cpp
class AMaterial : public IMaterial {
    public:
        virtual ~AMaterial() = default;

        void setColor(double r, double g, double b) override;
        void setName(const std::string &type) override;

        virtual Vector3D getColor(const Ray &ray, const RayHit &hit) const = 0;
        Vector3D getColor() const override;
        std::string getName() const override;

        virtual bool scatter(const Ray &ray, const RayHit &hit, Scatter &scatter) const = 0;
    protected:
        Vector3D _color;
        std::string _name;
    private:
};
```

### ARenderer

All renderers must heritate from the `ARender` class and implement the `render` function.  

```cpp
class ARender : public IRender {
    public:
        ARender();
        virtual ~ARender() = default;

        virtual void render(Scene &scene) = 0;

        void setFilename(const std::string &filename) override;

        Vector3D castRay(double u, double v, const RayTracer::Scene &scene, std::size_t depth);
        Vector3D castRay(
            const Ray &ray,
            const RayTracer::Scene &scene,
            std::size_t depth,
            Primitives::IPrimitive *lastPrimitive = nullptr
        );

        void setMaxDepth(int maxDepth) override;
        void setSamples(int samples) override;

        int getMaxDepth() const override;
        int getSamples() const override;
    protected:
        std::string _filename;
        int _maxDepth;
        int _samples;
        void updateProgress(int pixelsRendered, int totalPixels, std::string message = "");
    private:
        std::string _message;
        RayTracer::Lights::DirectionalLight *_light;
        Vector3D randomInUnitSphere();
        double _lastProgress = -1.0;
        time_t _startTime;
};
```
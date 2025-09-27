```cpp
struct Entity {
    enum class entityType {
        SHAPE,
        SOUND,
    };
    TransMatrix transMatrix;
    entityType type;
    std::string value;
};

struct Event {
    // on vera apres (fuck le sbmm)
};

class IGraphicLib {
    public:
    virtual void drawEntity(const Entity &entity) = 0; // ptete const (à voir)
    virtual std::vector<Event> getEvents() const noexept = 0;
};
```
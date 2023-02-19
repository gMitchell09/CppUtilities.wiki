# Welcome to the CppUtilities Wiki!


##### Table of Contents
- [Overview](#overview)
- [AutoRegistration Factory](#autoregistration-factory)
- [Type Lists](#type-lists)
- [UIStateStorage](#uistatestorage)


## Overview
This is a collection of tools thrown together into a single, cohesive example and baseline for writing new C\+\+ projects.  From an "Auto Registration" factory to type-list generating macros to EnTT rendering tools, this collection of snippets has been very useful in my career as I've rapidly designed and built C\+\+ applications.

## AutoRegistration Factory
In ComponentAutoFactory.h there is an example implementation of this factory that reduces the amount of boilerplate required to follow a "Factory" design pattern.

```cpp
#define COMPONENT(x) struct x : AutoRegistration<x>
#define SUBCLASSCOMPONENT(x, parents) struct x : AutoRegistration<x>, parents
#define NAME(x) static bool dummy() { return s_registered; } static std::string name() { return x; }
#define DESC(x) static std::string description() { return x; }

template <class ComponentT>
struct AutoRegistration {
    friend ComponentT;
public:
    using This_t = ComponentT;

    static bool registerT() {
        const auto name = ComponentT::name();

        ComponentRegistry::Get().registerComponent<ComponentT>(name);
        return true;
    }

protected:
    static bool s_registered;
};

template <class ComponentT>
bool AutoRegistration<ComponentT>::s_registered =
    AutoRegistration<ComponentT>::registerT();
```

Example Usage:
```cpp
COMPONENT(MyComponent) {
    NAME("Fancy Component"); // This serves two purposes, it defines a printable name for users of the application and it also forces generation of the dummy() method which forces the compiler to not optimize away the s_registered static member.
    DESC("Fancy Description...");

    // ... member variables and functions and whatnot go here
};

COMPONENT(MyOtherComponent) {
    NAME("Another Fancy Component");
    DESC("Fancy Description...");
};

COMPONENT(MyThirdComponent) {
    NAME("Third Fancy Component");
    DESC("Fancy Description...");
};

// elsewhere...
entt::registry entityRegistry;
entt::entity entity = // ... some entity we want to add the component to
auto& compRegistry = ComponentRegistry.Get();
std::string newCompName = // get from user, combobox, text input, cin, whatever...
bool success = compRegistry.tryCreate(newCompName, entityRegistry, entity);
// or
ComponentTypeID compId = // get from user... combobox, text input, ...
bool success = compRegistry.tryCreate(compId, entityRegistry, entity);
```

## Type Lists
This snippet is useful for generating a tuple of types incrementally.  E.g.: defining a ton of types in a bunch of separate headers and aggregating sets of types without a ton of repeated boilerplate or fragile manually created lists.

In Components.h there are macros defined:
- BEGIN_LIST(List Name) -> Starts a new type list instance
- ADD_TO_LIST(List Name, Type Alias, Type Name) -> Adds a type to the type list, adds another tuple into the type stack
- END_LIST(List Name) -> Walks down the list of tuples to find the "highest" tuple in the type stack

```cpp
BEGIN_LIST(TestList)
ADD_TO_LIST(TestList, Int, int);
ADD_TO_LIST(TestList, Float, float);
ADD_TO_LIST(TestList, Double, double);
ADD_TO_LIST(TestList, String, std::string);
END_LIST(TestList)
static_assert(std::is_same_v<TestListTuple, std::tuple<int, float, double, std::string>>, "List tuple does not match test case");
```


## UIStateStorage
This struct is useful for creating a scratch space for UI data (primarily for when ImGUI is being used since the amount of stored state is minimized between frames).  Instead of packing our component structs (in an ECS architecture) with intermediate user-input data which could significantly affect our cache-coherence this struct allows storage in compilation-unit static fields (or in any another container).

```cpp
// MyClass.h
#include <array>
#include <string>

class MyClass {
    int X;
    float Y;
    double Z;
    std::string Name;

    public:
    void Draw();
    // other methods...
};

// MyClass.cpp
#include "MyClass.h"
#include "UIState.h"

#include <misc/cpp/imgui_stdlib.h>

static UIStateStorage<UniqueIDType, int, float, double, std::string> s_StateStorage;

void MyClass::Draw() {
    auto [xLabel, xDataPtr] = s_StateStorage.getDataPtr<decltype(X)>("X", this->X);
    auto [yLabel, yDataPtr] = s_StateStorage.getDataPtr<decltype(Y)>("Y", this->Y);
    auto [zLabel, zDataPtr] = s_StateStorage.getDataPtr<decltype(Z)>("Z", this->Z);
    auto [nameLabel, nameDataPtr] = s_StateStorage.getDataPtr<decltype(Name)>("Name", this->Name);

    ImGui::InputInt(xLabel, xDataPtr);
    ImGui::InputFloat(yLabel, yDataPtr);
    ImGui::InputDouble(zlabel, zDataPtr);
    ImGui::InputText(nameLabel, nameDataPtr);

    if (ImGui::Button("Save")) {
    	X = *xDataPtr;
        Y = *yDataPtr;
        Z = *zDataPtr;
        Name = *nameDataPtr;
    }
}
```
#include <Geode/Geode.hpp>
#include <Geode/modify/CCParticleSystemQuad.hpp>
#include <Geode/modify/GameObject.hpp>

using namespace geode::prelude;

// No dibuja particulas
class $modify(OptParticles, CCParticleSystemQuad) {
    void draw() override {
        if (Mod::get()->getSettingValue<bool>("disable-particles")) return;
        CCParticleSystemQuad::draw();
    }
};

// Oculta decoracion solo dentro de un nivel
class $modify(OptDeco, GameObject) {
    void setVisible(bool v) override {
        if (v
            && PlayLayer::get()
            && Mod::get()->getSettingValue<bool>("hide-deco")
            && m_objectType == GameObjectType::Decoration) {
            v = false;
        }
        GameObject::setVisible(v);
    }
};

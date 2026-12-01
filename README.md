# Phoenix Ash

A 2D shooter for touch screens in Unity. Touch or drag to turn the player; it fires on its own whenever an enemy is in its line of fire. Enemies appear in the upper half of the screen and head for the player, every enemy that reaches the death zone costs health, and new weapons unlock as the score grows.

## Architecture

Everything is bound in one Zenject installer, [`BootstrapInstaller`](Assets/Scripts/Installers/BootstrapInstaller.cs), on the `SceneContext` in `Main.unity`. Bullets and enemies are created and reused through a generic factory and pool written for this project, in [`Assets/Scripts/Core/`](Assets/Scripts/Core).

```mermaid
flowchart TB
  INST[BootstrapInstaller] -->|"binds each as IFactoryMarker"| FACT["BulletFactory, EnemyFactory<br/>Factory#lt;T#gt;"]
  FACT -->|"injected as a list"| FM[FactoryManager]
  PM[PoolManager] -->|"GetFactory#lt;T#gt;()"| FM
  PM -->|"first request for T"| BP["BasePool#lt;T#gt;"]
  BP -->|"Create()"| FACT
  BP -->|"hands out"| OBJ["Bullet, Enemy<br/>IPoolObject"]
  OBJ -.->|"OnDeactivation"| BP
  GF[GameFlow] -->|"OnGameStart, OnEndGame"| GPM[GameplayManager]
  GPM -->|"Get#lt;Enemy#gt;()"| PM
  WM[WeaponManager] -->|"GetPool#lt;Bullet#gt;()"| PM
  WM -->|"Init(bullet pool)"| W["Weapon assets<br/>Single, Queue, ShotGun"]
```

## Design decisions

- **Factories are looked up by what they make.** Each factory is bound as `IFactoryMarker`; Zenject injects all of them into [`FactoryManager`](Assets/Scripts/Core/Factory/FactoryManager.cs) as a list, and `GetFactory<T>()` returns the one whose `ProductType` is `T`. [`Factory<T>`](Assets/Scripts/Core/Factory/Factory.cs) is the base; [`BulletFactory`](Assets/Scripts/Factories/BulletFactory.cs) and [`EnemyFactory`](Assets/Scripts/Factories/EnemyFactory.cs) load their prefab from `Resources` once and instantiate copies of it.
  *Why:* a new pooled type needs one factory class and one `BindFactory<F>()` line in [`BootstrapInstaller`](Assets/Scripts/Installers/BootstrapInstaller.cs); the managers don't change.

- **One pool per type, created on first request.** [`PoolManager`](Assets/Scripts/Core/PoolSystem/PoolManager.cs) keeps a `Dictionary<Type, IPool>` and builds a [`BasePool<T>`](Assets/Scripts/Core/PoolSystem/BasePool.cs) with the matching factory the first time a type is asked for. [`Pool<T>`](Assets/Scripts/Core/PoolSystem/Pool.cs) only accepts types that are both `IPoolObject` and factory products.
  *Why:* callers write `poolManager.Get<Enemy>()` and never set a pool up by hand, and the generic constraints keep types that can't be pooled out at compile time.

- **Pooled objects return themselves.** [`IPoolObject`](Assets/Scripts/Core/PoolSystem/IPoolObject.cs) has an `OnDeactivation` event. The pool subscribes when it hands an object out; [`Bullet`](Assets/Scripts/Weapons/Bullet.cs) and [`Enemy`](Assets/Scripts/Units/Enemy.cs) raise it in `Deactivate()` and then clear it.
  *Why:* a bullet that leaves the screen or hits an enemy just deactivates itself and never needs a reference to the pool, and clearing the event stops handlers from piling up across reuses.

- **Weapons are ScriptableObject assets that share one bullet pool.** [`Weapon`](Assets/Scripts/Weapons/ScriptableWeaponsDeclaration/Weapon.cs) holds the fire rate and the bullet speed; [`SingleWeapon`](Assets/Scripts/Weapons/ScriptableWeaponsDeclaration/SingleWeapon.cs), [`QueueWeapon`](Assets/Scripts/Weapons/ScriptableWeaponsDeclaration/QueueWeapon.cs) (a burst) and [`ShotGunWeapon`](Assets/Scripts/Weapons/ScriptableWeaponsDeclaration/ShotGunWeapon.cs) (several bullets side by side) only override `Shoot`. [`WeaponManager`](Assets/Scripts/Weapons/WeaponManager.cs) loads them from `Resources/Weapons`, gives each the bullet pool and unlocks a weapon when the score reaches its threshold in [`GameConfig`](Assets/Scripts/GameConfiguration/GameConfig.cs).
  *Why:* tuning a weapon or an unlock score is an asset edit, not a code change.

- **The screen order lives in one place.** [`GameFlow`](Assets/Scripts/GameFlow/GameFlow.cs) decides which view comes next (Start, Game, Game Over, then Start or Game again) and hands each view a callback for when it closes. [`ViewManager`](Assets/Scripts/Core/ViewSystem/ViewManager.cs) only returns the view instance the installer created, and [`GameplayManager`](Assets/Scripts/Views/GameView/GameplayManager.cs) starts and stops a round on `GameFlow.OnGameStart` and `OnEndGame`.
  *Why:* views don't reference each other, so the flow can change without touching any screen.

## How it was made

Written by hand, without AI, between October and December 2022. The 2025 commits only upgrade the project to Unity 6 and update this README; the game code is unchanged since 2022.

## Getting started

1. Open the project in Unity 6000.2.6f2.
2. Open `Assets/Scenes/Main.unity` and press Play. Click or drag in the Game view to aim.
3. Tuning lives in `Assets/Resources/Config/GameConfig.asset`: the starting weapon, points per kill, the enemy spawn interval, the spawn offset from the screen edges, and the score that unlocks each weapon.

Built with Zenject (included in `Assets/Plugins/Zenject` under its own license), SerializableDictionary (in `Assets/SerializableDictionary`), TextMeshPro and Unity's 2D physics.

# WeaponTemplate Class
WeaponTeplate is a class that contains all info about weapons. Once the game start, all the info are put into a list that contains all weapons data.
# Properties
`public abstract int SandboxIndex { get; }` WeaponTemplate.SandboxIndex is the order of the weapon in the sandbox panel. Common is 1 and Godly is 6.

`public abstract Rarity WeaponRarity { get; }` WeaponTemplate.WeaponRarity is the rarity of the weapon. The enumerated Rarity contains all 6 rarity from Common to Godly.

`public abstract string WeaponName { get; }` WeaponTemplate.WeaponName is the name of the weapon;

`public abstract string Icon { get; }` WeaponTemplate.Icon is the Icon of the weapon.

`public abstract void EditTower(Tower tower);` WeaponTemplate.EditTower is called when you select this weapon.

# Example
This Example is the dart weapon.                           
public class Dart : WeaponTemplate`                                                               `
   `{                                                                                             `
       `public override int SandboxIndex => 1;                                                    `
       `public override Rarity WeaponRarity => Rarity.Common;                                     `
       `public override string WeaponName => "Dart";                                              `
        public override string Icon => VanillaSprites.SharpShotsUpgradeIcon;
        public override void EditTower(Tower tower)
        {
            var towerModel = tower.rootModel.Duplicate().Cast<TowerModel>();
            var wpn = Game.instance.model.GetTowerFromId("DartMonkey").GetAttackModel().Duplicate();
            wpn.range = tower.towerModel.range;
            towerModel.AddBehavior(wpn);
            tower.UpdateRootModel(towerModel);
        }
    }`

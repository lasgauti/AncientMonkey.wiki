  public class Dart : WeaponTemplate                                                                             
    {                                                                             
        public override int SandboxIndex => 1;                                                                             
        public override Rarity WeaponRarity => Rarity.Common;                                                                             
        public override string WeaponName => "Dart";
        public override string Icon => VanillaSprites.SharpShotsUpgradeIcon;                                                                             
        public override void EditTower(Tower tower)                                                                             
        {                                                                             
            var towerModel = tower.rootModel.Duplicate().Cast<TowerModel>();                                                                             
            var wpn = Game.instance.model.GetTowerFromId("DartMonkey").GetAttackModel().Duplicate();                                                                             
            wpn.range = tower.towerModel.range;                                                                             
            towerModel.AddBehavior(wpn);                                                                             
            tower.UpdateRootModel(towerModel);                                                                             
        }                                                                             
    }                                                                             
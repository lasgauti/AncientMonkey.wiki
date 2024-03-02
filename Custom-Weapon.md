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
                                             
public class Giant : BaseClass                                    
    {                                    
        public override string Name => "Giant";                                    
        public override string Description => "With Dr.Monkeys Giant Potion all monkeys can grow to the size of pat fusty";

        public override string Pros => "All Towers Become BIG";

        public override string Cons => "FirstLineOfCons\nSecondLineOfCons";

        public override Sprite Icon => ModContent.GetSprite<ClassesRemasteredMain>("Giant");
        public override void EditTower(Tower tower)
        {
            var Tower = tower.rootModel.Cast<TowerModel>().Duplicate();
            Tower.displayScale = 1.3f;
            tower.UpdateRootModel(Tower);
        }
    }

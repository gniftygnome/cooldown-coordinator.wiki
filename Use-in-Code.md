
# How to Coordinate your Cooldowns

## Implement the CoordinatedCooldown interface in your block entity

Implement the CoordinatedCooldown interface in your block entity -- this enables you to receive cooldown coordination notifications.  For example:

```java
import net.gnomecraft.cooldowncoordinator.*;

public class MyEntity extends LockableContainerBlockEntity implements Inventory, CoordinatedCooldown {
    public final static int defaultCooldown = 8;  // 4 redstone ticks, just like vanilla
    private int transferCooldown;

    // [...]

    public void notifyCooldown() {
        if (world == null) {
            return;
        }

        if (this.lastTickTime >= world.getTime()) {
            this.transferCooldown = MyEntity.defaultCooldown - 1;
        } else {
            this.transferCooldown = MyEntity.defaultCooldown;
        }

        this.markDirty();
    }

}
```

## Call the CooldownCoordinator.notify method when you should

Call the CooldownCoordinator.notify method when you have pushed an item to another inventory AND that inventory was previously empty.  This will deliver a notification to the block entity you pushed the item to.  For example:

```java
import net.gnomecraft.cooldowncoordinator.*;

public class MyEntity extends LockableContainerBlockEntity implements Inventory, CoordinatedCooldown {
    // [...]

    // Fabric transfer API implementation; uses coordinated cooldown notification.
    private boolean push(World world, BlockPos pos, BlockState state, MyEntity entity) {
        Direction facing = state.get(MyBlock.FACING);
        BlockEntity targetEntity = world.getBlockEntity(pos.offset(facing));
        Storage<ItemVariant> sourceStorage = ItemStorage.SIDED.find(world, pos, state, entity, facing);
        Storage<ItemVariant> targetStorage = ItemStorage.SIDED.find(world, pos.offset(facing), facing.getOpposite());

        if (sourceStorage != null && targetStorage != null) {
            boolean targetEmpty = CooldownCoordinator.isItemStorageEmpty(targetStorage);

            if (StorageUtil.move(sourceStorage, targetStorage, variant -> true, 1, null) > 0) {
                if (targetEmpty) {
                    CooldownCoordinator.notify(targetEntity);
                }
                if (targetEntity != null) {
                    targetEntity.markDirty();
                }

                return true;
            }
        }

        return false;
    }
}
```

## Set your own cooldown when you push or pull an item.

Vanilla behavior is to set its own transferCooldown to 8 ticks (4 redstone ticks) whenever an item-transferring block entity pushes or pulls an item.  This library is designed to allow participants to select other cooldown durations than 8 ticks.  Fundamentally, this may cause strange interactions with other members of the item transfer network, but that is up to you (and who knows, maybe it is useful).

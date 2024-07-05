# Home
If you want to add compatibility with Elytra Trims to your mod [ElytraTrimsAPI](https://github.com/kikugie/elytra-trims/blob/kotlin/src/main/java/dev/kikugie/elytratrims/api/ElytraTrimsAPI.java) class has several methods for common compatibility functions.

## Importing Elytra Trims
First add the Modrinth Maven repository to your project (see the [guide](https://support.modrinth.com/en/articles/8801191-modrinth-maven)).  
Next add the soft dependency on Elytra Trims:
```groovy
dependencies {
  modCompileOnly("maven.modrinth:elytratrims:${project.elytra_trims_version}")
}
```
You don't need to pass the built for the exact Minecraft version you're using, since API methods have the same signatures on all versions.

## Recommended approach
This is applicable if you have a custom elytra item. Usually, you don't need a custom renderer at all. Instead you can inject your elytra texture like this:
```java
@Mixin(ElytraFeatureRenderer.class)
public class ElytraFeatureRendererMixin {
    @ModifyExpressionValue(method = "render(Lnet/minecraft/client/util/math/MatrixStack;Lnet/minecraft/client/render/VertexConsumerProvider;ILnet/minecraft/entity/LivingEntity;FFFFFF)V", at = @At(value = "INVOKE", target = "Lnet/minecraft/item/ItemStack;isOf(Lnet/minecraft/item/Item;)Z"))
    private boolean isUsingMyElytra(boolean original, @Local(ordinal = 0) ItemStack stack, @Share("isMyElytra") LocalBooleanRef ref) {
        if (stack.getItem() instanceof MyElytraItem) {
            ref.set(true);
            return true;
        }
        return original;
    }

    @ModifyVariable(method = "render(Lnet/minecraft/client/util/math/MatrixStack;Lnet/minecraft/client/render/VertexConsumerProvider;ILnet/minecraft/entity/LivingEntity;FFFFFF)V", at = @At(value = "INVOKE", target = "Lnet/minecraft/client/util/math/MatrixStack;push()V"))
    private Identifier putNewTexture(Identifier value, MatrixStack matrixStack, VertexConsumerProvider vertexConsumerProvider, int i, LivingEntity living, @Share("isMyElytra") LocalBooleanRef ref) {
        return ref.get() ? MyElytraItem.TEXTURE : value;
    }
}
```
This code, will be compatible with all Elytra Trims features. (And other mods too!)

## Rendering trims (and other features)
In case you need the custom `FeatureRenderer` implementation, use `ElytraTrimsAPI.renderFeatures()` after you have rendered your model. Remember to check if mod id "elytratrims" is loaded before calling the method. If it's set up this way, player's client won't crash if they don't have Elytra Trims installed.

## Configuring cape texture
Elytra Trims has a config functionality to disable cape texture on elytras. You can check if cape should be hidden with `ElytraTrimsAPI.shouldShowCape()`.

## Is this item an elytra
Elytra implementations are quite inconsistent across mods. Elytra Trims uses `ElytraTrimsAPI.isProbablyElytra()` to detect modded elytras when adding trimmable tags, recipes, item model rendering and more. Use this if you need to.
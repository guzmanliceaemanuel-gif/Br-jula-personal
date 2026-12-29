
name: Build
on: [push, workflow_dispatch]
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/setup-java@v4
        with:
          java-version: '17'
          distribution: 'temurin'
      - uses: gradle/actions/setup-gradle@v3
        with:
          gradle-version: '8.1.1'
      - name: Crear todo el mod
        run: |
          mkdir -p src/main/java/com/tumod/buscador src/main/resources/META-INF src/main/resources/assets/buscador/lang src/main/resources/assets/buscador/models/item
          cat > settings.gradle <<'EOF'
          pluginManagement { repositories { gradlePluginPortal(); maven { url = 'https://maven.minecraftforge.net/' } } }
          EOF
          cat > build.gradle <<'EOF'
          plugins { id 'java'; id 'net.minecraftforge.gradle' version '6.0.+' }
          version = '1.0'
          group = 'com.tumod'
          base { archivesName = 'buscador' }
          java.toolchain.languageVersion = JavaLanguageVersion.of(17)
          minecraft { mappings channel: 'official', version: '1.20.1' }
          repositories { maven { url = 'https://maven.minecraftforge.net/' } }
          dependencies { minecraft 'net.minecraftforge:forge:1.20.1-47.2.0' }
          tasks.withType(JavaCompile).configureEach { options.encoding = 'UTF-8' }
          EOF
          cat > src/main/resources/META-INF/mods.toml <<'EOF'
          modLoader="javafml"
          loaderVersion="[47,)"
          license="MIT"
          [[mods]]
          modId="buscador"
          version="1.0"
          displayName="Brujula Buscadora"
          description="Busca estructuras y biomas y te teletransporta"
          [[dependencies.buscador]]
          modId="forge"
          mandatory=true
          versionRange="[47,)"
          ordering="NONE"
          side="BOTH"
          [[dependencies.buscador]]
          modId="minecraft"
          mandatory=true
          versionRange="[1.20.1,1.21)"
          ordering="NONE"
          side="BOTH"
          EOF
          cat > src/main/resources/pack.mcmeta <<'EOF'
          {"pack":{"description":"buscador","pack_format":15}}
          EOF
          cat > src/main/resources/assets/buscador/lang/es_es.json <<'EOF'
          {"item.buscador.compass":"Brujula Buscadora"}
          EOF
          cat > src/main/resources/assets/buscador/models/item/compass.json <<'EOF'
          {"parent":"item/generated","textures":{"layer0":"minecraft:item/compass_16"}}
          EOF
          cat > src/main/java/com/tumod/buscador/BuscadorMod.java <<'EOF'
          package com.tumod.buscador;
          import net.minecraft.world.item.*;
          import net.minecraftforge.event.BuildCreativeModeTabContentsEvent;
          import net.minecraftforge.eventbus.api.IEventBus;
          import net.minecraftforge.fml.common.Mod;
          import net.minecraftforge.fml.javafmlmod.FMLJavaModLoadingContext;
          import net.minecraftforge.registries.*;
          @Mod("buscador")
          public class BuscadorMod {
              public static final DeferredRegister<Item> ITEMS = DeferredRegister.create(ForgeRegistries.ITEMS, "buscador");
              public static final RegistryObject<Item> COMPASS = ITEMS.register("compass", () -> new CompassItem(new Item.Properties().stacksTo(1)));
              public BuscadorMod() {
                  IEventBus bus = FMLJavaModLoadingContext.get().getModEventBus();
                  ITEMS.register(bus);
                  bus.addListener(this::addToCreative);
                  ModNetwork.register();
              }
              private void addToCreative(BuildCreativeModeTabContentsEvent e) {
                  if (e.getTabKey() == CreativeModeTabs.TOOLS_AND_UTILITIES) e.accept(COMPASS);
              }
          }
          EOF
          cat > src/main/java/com/tumod/buscador/CompassItem.java <<'EOF'
          package com.tumod.buscador;
          import net.minecraft.client.Minecraft;
          import net.minecraft.world.*;
          import net.minecraft.world.entity.player.Player;
          import net.minecraft.world.item.*;
          import net.minecraft.world.level.Level;
          import net.minecraftforge.api.distmarker.Dist;
          import net.minecraftforge.fml.DistExecutor;
          public class CompassItem extends Item {
              public CompassItem(Properties p) { super(p); }
              @Override public InteractionResultHolder<ItemStack> use(Level level, Player player, InteractionHand hand) {
                  if (level.isClientSide) DistExecutor.unsafeRunWhenOn(Dist.CLIENT, () -> () -> Minecraft.getInstance().setScreen(new CompassScreen()));
                  return InteractionResultHolder.sidedSuccess(player.getItemInHand(hand), level.isClientSide);
              }
          }
          EOF
          cat > src/main/java/com/tumod/buscador/CompassScreen.java <<'EOF'
          package com.tumod.buscador;
          import net.minecraft.client.Minecraft;
          import net.minecraft.client.gui.GuiGraphics;
          import net.minecraft.client.gui.components.Button;
          import net.minecraft.client.gui.screens.Screen;
          import net.minecraft.core.registries.Registries;
          import net.minecraft.network.chat.Component;
          import net.minecraft.resources.ResourceLocation;
          import java.util.*;
          public class CompassScreen extends Screen {
              private List<ResourceLocation> items = new ArrayList<>();
              private int page = 0;
              private boolean biomes = false;
              private static final int PER_PAGE = 8;
              public CompassScreen() { super(Component.literal("Buscar")); }
              @Override protected void init() { load(); }
              private void load() {
                  page = 0;
                  if (Minecraft.getInstance().level != null) {
                      var reg = Minecraft.getInstance().level.registryAccess();
                      items = new ArrayList<>(biomes ? reg.registryOrThrow(Registries.BIOME).keySet() : reg.registryOrThrow(Registries.STRUCTURE).keySet());
                      items.sort(Comparator.comparing(ResourceLocation::toString));
                  }
                  buildButtons();
              }
              private void buildButtons() {
                  this.clearWidgets();
                  int x = this.width / 2 - 110, y = this.height / 2 - 90, start = page * PER_PAGE;
                  this.addRenderableWidget(Button.builder(Component.literal(biomes ? "Estructuras" : "[Estructuras]"), btn -> { biomes = false; load(); }).bounds(x, y - 28, 108, 20).build());
                  this.addRenderableWidget(Button.builder(Component.literal(biomes ? "[Biomas]" : "Biomas"), btn -> { biomes = true; load(); }).bounds(x + 112, y - 28, 108, 20).build());
                  for (int i = 0; i < PER_PAGE && start + i < items.size(); i++) {
                      ResourceLocation id = items.get(start + i);
                      this.addRenderableWidget(Button.builder(Component.literal(id.toString()), btn -> { ModNetwork.sendToServer((biomes ? "biome:" : "structure:") + id); this.onClose(); }).bounds(x, y + i * 24, 220, 20).build());
                  }
                  int maxPage = Math.max(0, (items.size() - 1) / PER_PAGE);
                  this.addRenderableWidget(Button.builder(Component.literal("< Anterior"), btn -> { if (page > 0) { page--; buildButtons(); } }).bounds(x, y + PER_PAGE * 24 + 6, 108, 20).build());
                  this.addRenderableWidget(Button.builder(Component.literal("Siguiente >"), btn -> { if (page < maxPage) { page++; buildButtons(); } }).bounds(x + 112, y + PER_PAGE * 24 + 6, 108, 20).build());
              }
              @Override public void render(GuiGraphics g, int mx, int my, float p) {
                  this.renderBackground(g);
                  int maxPage = Math.max(0, (items.size() - 1) / PER_PAGE);
                  g.drawCenteredString(this.font, (biomes ? "Biomas" : "Estructuras") + " (" + items.size() + ") Pagina " + (page + 1) + "/" + (maxPage + 1), this.width / 2, this.height / 2 - 135, 0xFFFFFF);
                  super.render(g, mx, my, p);
              }
              @Override public boolean isPauseScreen() { return false; }
          }
          EOF
          cat > src/main/java/com/tumod/buscador/ModNetwork.java <<'EOF'
          package com.tumod.buscador;
          import net.minecraft.core.BlockPos;
          import net.minecraft.core.registries.Registries;
          import net.minecraft.network.FriendlyByteBuf;
          import net.minecraft.network.chat.Component;
          import net.minecraft.resources.*;
          import net.minecraft.server.level.*;
          import net.minecraft.world.level.biome.Biome;
          import net.minecraft.world.level.levelgen.Heightmap;
          import net.minecraftforge.network.*;
          import net.minecraftforge.network.simple.SimpleChannel;
          import java.util.*;
          import java.util.function.Supplier;
          public class ModNetwork {
              private static final String VERSION = "1";
              public static final SimpleChannel CHANNEL = NetworkRegistry.newSimpleChannel(new ResourceLocation("buscador", "main"), () -> VERSION, VERSION::equals, VERSION::equals);
              public static void register() { CHANNEL.registerMessage(0, LocatePacket.class, LocatePacket::encode, LocatePacket::decode, LocatePacket::handle, Optional.of(NetworkDirection.PLAY_TO_SERVER)); }
              public static void sendToServer(String id) { CHANNEL.sendToServer(new LocatePacket(id)); }
              public static class LocatePacket {
                  private final String id;
                  public LocatePacket(String id) { this.id = id; }
                  public static void encode(LocatePacket m, FriendlyByteBuf b) { b.writeUtf(m.id); }
                  public static LocatePacket decode(FriendlyByteBuf b) { return new LocatePacket(b.readUtf()); }
                  public static void handle(LocatePacket m, Supplier<NetworkEvent.Context> ctx) {
                      ctx.get().enqueueWork(() -> {
                          ServerPlayer player = ctx.get().getSender();
                          if (player == null) return;
                          ServerLevel level = player.serverLevel();
                          boolean biome = m.id.startsWith("biome:");
                          String name = m.id.substring(m.id.indexOf(':') + 1);
                          player.sendSystemMessage(Component.literal("Buscando " + name + "..."));
                          BlockPos found = null;
                          if (biome) {
                              var key = ResourceKey.create(Registries.BIOME, new ResourceLocation(name));
                              var holder = level.registryAccess().registryOrThrow(Registries.BIOME).getHolder(key);
                              if (holder.isEmpty()) { player.sendSystemMessage(Component.literal("No existe: " + name)); return; }
                              var result = level.findClosestBiome3d(h -> h.is(key), player.blockPosition(), 20000, 32, 64);
                              if (result != null) found = result.getFirst();
                          } else {
                              var key = ResourceKey.create(Registries.STRUCTURE, new ResourceLocation(name));
                              var holder = level.registryAccess().registryOrThrow(Registries.STRUCTURE).getHolder(key);
                              if (holder.isEmpty()) { player.sendSystemMessage(Component.literal("No existe: " + name)); return; }
                              var set = net.minecraft.core.HolderSet.direct(holder.get());var result = level.getChunkSource().getGenerator().findNearestMapStructure(level, set, player.blockPosition(), 10000, false); if (result != null) found = result.getFirst();
                          }
                          if (found == null) { player.sendSystemMessage(Component.literal("No se encontro: " + name)); return; }
                          int y = level.getHeight(Heightmap.Types.MOTION_BLOCKING_NO_LEAVES, found.getX(), found.getZ());
                          player.teleportTo(level, found.getX() + 0.5, y + 1, found.getZ() + 0.5, player.getYRot(), player.getXRot());
                          player.sendSystemMessage(Component.literal("Teletransportado a " + name + " en " + found.getX() + ", " + y + ", " + found.getZ()));
                      });
                      ctx.get().setPacketHandled(true);
                  }
              }
          }
          EOF
      - run: gradle build --no-daemon
      - uses: actions/upload-artifact@v4
        with:
          name: buscador-mod
          path: build/libs/*.jar

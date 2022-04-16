# EventBus

## Signals

### bgm_changed

The "stream" key will set the background music andthe "playing" will set whenever the music is playing

### ui_visibility_changed

Expects a "visible" boolean key

### change_scene

Scene Transitions, expects "scene" key

### small_screen_shake

screenshakes

### game_paused

pauses the game - used by PauseMenu.gd

### game_exit

called once on game ends (or is restarted)

### crt_filter_toggle

#settings signals

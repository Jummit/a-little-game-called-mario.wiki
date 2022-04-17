## Members

### menus[↪](https://github.com/a-little-org-called-mario/a-little-game-called-mario/blob/main/scenes/ui/PauseMenu.gd#L20)

 Godot nodes

 all of our submenus, ordered according to SUBMENU



### labels[↪](https://github.com/a-little-org-called-mario/a-little-game-called-mario/blob/main/scenes/ui/PauseMenu.gd#L26)

 all of our submenu items, ordered according to SUBMENU



## Methods

### pause_toggle(data: bool)[↪](https://github.com/a-little-org-called-mario/a-little-game-called-mario/blob/main/scenes/ui/PauseMenu.gd#L165)

 Callback for the signal "game_paused".

  @data: the desired pause state for the game

  @save: whether or not this should save settings on un-pause



### set_item_style()[↪](https://github.com/a-little-org-called-mario/a-little-game-called-mario/blob/main/scenes/ui/PauseMenu.gd#L191)

 Updates and restyles each submenu item. Should be called whenever the currently selected item is changed.



### wavify(item: RichTextLabel, amp: int = 25, freq: int = 1)[↪](https://github.com/a-little-org-called-mario/a-little-game-called-mario/blob/main/scenes/ui/PauseMenu.gd#L206)

 Sets a label's BBCode text to a yellow, wavy version of its normal text. Really only meant to be used in set_item_style.

  @item: the RichTextLabel we want to make C O O L

  @amp:  the amplitude of the wave effect, default=25

  @freq: the frequency of the wave effect, default=1



### go_to_menu(menu: int)[↪](https://github.com/a-little-org-called-mario/a-little-game-called-mario/blob/main/scenes/ui/PauseMenu.gd#L220)

 Sets the currently active menu. Should be called whenever the desired menu is changed.

  @menu: the menu we want to switch to (should be assigned from the SUBMENU enum)



### cam_lean_select(delta: int, label: RichTextLabel)[↪](https://github.com/a-little-org-called-mario/a-little-game-called-mario/blob/main/scenes/ui/PauseMenu.gd#L244)

 Updates the camera lean value in the global Settings.

  @delta: whether or not to move the faux-slider right (1) or left (-1)

  @label: the label that needs to be updated with the new value



### screen_shake_toggle(label: RichTextLabel)[↪](https://github.com/a-little-org-called-mario/a-little-game-called-mario/blob/main/scenes/ui/PauseMenu.gd#L272)

 Updates the screen shake value in the global Settings.

  @label: the label that needs to be updated with the new value



### crt_filter_toggle(label: RichTextLabel)[↪](https://github.com/a-little-org-called-mario/a-little-game-called-mario/blob/main/scenes/ui/PauseMenu.gd#L280)

 Updates the CRT filter value in the global Settings.

  @label: the label that needs to be updated with the new value



### volume_select(delta: int, label: RichTextLabel)[↪](https://github.com/a-little-org-called-mario/a-little-game-called-mario/blob/main/scenes/ui/PauseMenu.gd#L293)

 Updates the volume value for the currently selected bus in the global Settings.

  @delta: whether or not to move the faux-slider right (1) or left (-1)

  @label: the label that needs to be updated with the new value

 NOTE (jam):   If we add more audio buses that need to be managed separately (i.e., a voice acting bus with its own volume),

               the hacky ternary statement in this signal emission AS WELL AS the match statement in Main.gd's _on_volume_change

               will both need to be updated



### prepare_labels()[↪](https://github.com/a-little-org-called-mario/a-little-game-called-mario/blob/main/scenes/ui/PauseMenu.gd#L358)

 Prepares all the labels with the loaded Settings. Should ONLY be called in _ready().



[Source Code ↪](https://github.com/a-little-org-called-mario/a-little-game-called-mario/blob/main/scenes/ui/PauseMenu.gd)
# BallPlayer

	else:
		#sprite.play("idle")
		motion.x = lerp(motion.x, 0, 0.05)

## Description

	if Input.is_action_pressed("up"):
		motion.y -= ACCEL * acceleration_modifier
		"""
		sprite.play("run")
		# pointing the character in the direction he's running
		
		"""
	elif Input.is_action_pressed("down"):
		motion.y += ACCEL * acceleration_modifier
		"""
		sprite.play("run")
		
		

## Methods

### land()

Use this for wallbanging
### look_right()

#func shoot(projectile_scene: PackedScene):#	Spawn the projectile and move it to its origin point#	Origin is affected by changes to Sprite (ex: squashing)#	var projectile = projectile_scene.instance()#	get_parent().add_child(projectile)#	var shoot_dir := Vector2.LEFT if sprite.flip_h else Vector2.RIGHT#	#Changes ShootOrigin based on direction#	if shoot_dir == Vector2.LEFT:#		$Sprite/ShootOrigin.set_position(Vector2( -4, -16))#	else:#		$Sprite/ShootOrigin.set_position(Vector2( 4, -16))#	projectile.position = $Sprite/ShootOrigin.global_position#	Projectile handles movement#	projectile.start_moving(shoot_dir)
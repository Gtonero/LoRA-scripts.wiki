ยินดีต้อนรับ wiki จากกลุ่ม Facebook Stable Diffusion Thailand 
สคริปนี้ได้ถูกดัดแปลงจาก anon-1337 บางส่วน [เป็นคนในบอร์ด 4chan ไม่ทราบบุคคล]

พารามิเตอร์ใน Code นี้จะใช้ Powershell ในการรันคุณควรใช้คำสั่งนี้
* Open an administrator powershell window
* Type Set-ExecutionPolicy Unrestricted and answer A
* Close admin powershell window
เพื่อปลดล็อกในการอ่าน-เขียนคำสั่งได้ รันครั้งเดียวจะไม่ถามอีกเลย 

## Path parameter
* $name = ตามตรงชื่อโฟลเดอร์ Main ที่คุณต้องการฝึกฝนโมเดล โดยให้ชื่อ subfolder เป็นแบบนี้ 5_name และเอาไฟล์รูปภาพที่ต้องการใส่ไว้ในนั้น
* $postfix = ชื่อต่อท้ายไม่จำเป็น ไว้ใช้ในกรณีฝึกโมเดลไม่ต้องการทับกัน
* $ckpt = ระบุตำแหน่งของโมเดล เช่น Stable-diffusion/models/model.ckpt หรือ .safetensors
* $is_sd_v2_ckpt และ $is_sd_v2_768_ckpt = ไม่จำเป็นให้ใส่เป็น 0 ถ้าคุณไม่ได้ฝึกโมเดลจาก SD2
* $image_dir = ระบุ path ที่จะชี้ไปที่ train_folder ฝึกฝนรูปภาพ ไม่จำเป็นต้องใส่ทั้งหมดคุณเว้น $name ไว้จะได้ไม่ต้องแก้ path บ่อยๆ
* $output_dir = ระบุ path ที่จะให้ model lora คุณจะวางไว้ที่ไหน
* $output_name = หากคุณต้องการแก้ไขชื่อก็แก้ในนี้ ไม่จำเป็นต้องสนใจ
* $training_comment = ปัจจุบันยังใช้ไม่ได้ ยังไม่ได้ใส่ในคำสั่ง สคริป

## (optional) Additional paths
* $enable_netowrk = หากคุณต้องการฝึกโมเดลต่อเช่น underfitting ตั้งค่านี้ไว้ 1 
* $network_weights = ระบุโมเดล lora ที่ต้องการฝึกฝนซ้ำ
* $dim_from_weights = ถ้าระบุ 1 จะลดขนาด block weight ที่สำคัญน้อยลงเพื่อให้มีที่ว่างข้อมูลยัดมากขึ้น แต่ถ้าเพิ่มขนาด dim เช่นก่อนหน้านี้ใช้ 16 เพิ่มเป็น 18 คุณควรใช้ 0 เพื่อปิดมัน
* $reg_dir = ระบุโฟลเดอร์ที่ต้องการให้เป็นค่ากลาง จะลดความเป็น Style lora ลงไม่แนะนำให้ใช้ถ้าเทรน lora style 
* $vae_path = ระบุ Model VAE อาจจะไม่จำเป็น

## Main variables
* $max_train_epochs = ระบุจำนวน epochs ที่จะให้ model save ได้สูงสุดเท่าไร
* $max_train_steps = ระบุจำนวน steps ที่จะให้ model save steps สูงสุดเท่าไร
* $train_batch_size = ระบุจำนวน batch ที่จะฝึกฝน ระบุมากจะเร็วขึ้นแต่จะทำให้ Vram จะใช้มากขึ้น 
> batch size 2 512 6GB สามารถเทรนได้
* $resolution = ระบุขนาดรูปภาพที่ต้องการเทรน ยิ่งมากความแม่นยำขนาดเล็กจะสูงขึ้นแต่จะใช้เวลานานมากขึ้น
> ไม่ส่งผลต่อการ Generrate รูปเช่นฝึกฝน 1024 คุณใช้โมเดล SD1.5 แล้วเจนภาพ 1024 ไม่ได้ภาพเพี้ยนมากขึ้น
* $save_every_n_epochs = จะให้ save model ทุกๆเท่าไร แนะนำคือ 1 เพื่อให้เซฟตลอดเวลา
* $save_last_n_epochs = ไม่จำเป็นต้องสนใจ มันคือการระบุว่าจะให้ save สุดท้ายๆจริงเท่าไร
* $save_every_n_steps = ให้โมเดลนี้ save ทุกๆกี่ steps 
* $save_last_n_steps = ไม่ต้องสนใจ

***
* $max_token_length = ระบุ 75/150/225 เป็นความยาวของ Token Text-Encoder ในการฝึก
* $clip_skip = ระบุ clip ที่ใช้ในการฝึกฝนโดยอ้างอิงจากโมเดลหลักที่ใช้
* $train_with = ระบุ 2 หากฝึก Unet และ TE พร้อมกัน โดย 1 คือ Unet 0 คือ TE

## State
* $save_state = หากระบุ SD-scripts นั้นจะทำการเก็บพารามิเตอร์ทุกอย่างไว้ในไฟล์ 
> ข้อดีคือความคลาดเคลื่อนจะน้อยหากฝึกฝนซ้ำเมื่อเทียบกับ network_weights
> ข้อเสียคือ จะใช้พื้นที่อย่างมาก 1.5GB ขึ้นไปต่อการ save ไว้
* $resume = ระบุโฟลเดอร์ของ state เพื่อต้องการฝึกฝนซ้ำ [ต้องระบุ epochs ที่เหลือเช่นฝึกไป 7 คุณต้องลดเหลือ 3]

## (optional) Custom training time
* $desired_training_time = โดยหน่วยเป็นนาที หากคุณต้องการฝึกฝนเวลาที่กำหนดไว้ตั้งค่าอันนี้ได้
* $gpu_training_speed = โดยใช้หน่วยเป็น 1it/s หรือ 1s/it ให้อ้างอิงตาม GPU ที่คุณทำได้ขณะนั้นเพื่อไปใช้อ้างอิงคำนวณเวลาถูกต้อง

## Advanced variables
* $network_module = กำหนด module ที่ใช้ในการฝึก เช่น lycoris.kohya or networks.lora networks.dylora networks.lora_fa 
> ดั้งเดิมคือ networks.lora มาตรฐานฝึกฝนเร็วตั้งค่าไม่ยุ่งยาก
* $network_args = เป็นพารามิเตอร์สำหรับ module นั้นๆให้อ่านเอกสารที่จะใช้ด้วย
* $enable_args = หากใช้งาน network_args ควรตั้งเป็น 1

## Preset optimizer
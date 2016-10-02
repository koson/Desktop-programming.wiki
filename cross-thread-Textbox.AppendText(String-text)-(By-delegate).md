 การใช้งาน
Textbox.AppendText(String text) ใช้สำหรับ append ข้อมูลเข้าไปใน text box ชนิด multi lines และ auto scroll ไปยังบรรทัดสุดท้าย


ตัวอย่างการใช้ร่วมกับ Serial port
ช่องข้อความ
```c#
        private void serialPort1_DataReceived(object sender, System.IO.Ports.SerialDataReceivedEventArgs e)
        {
            string xx = serialPort1.ReadExisting();
            this.Invoke(new MethodInvoker(() => { textBox2.AppendText(xx); }));
        }
```
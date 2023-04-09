form1'deki textboxa yazılan yazıyı butona bastığımda form2'deki labele yazdırmak -
Form1'e 1 adet textbox ve 1 adet button ekleyelim. Form2'ye 1 adet label ekleyelim. İlk olarak textboxa yazdığım yazıyı form2'ye gönderebilmek için public form sınıfının dışına genel bir değişken tanımlıyorum.
 public partial class frmAdminLoginPage : Form
    {
        public frmAdminLoginPage()
        {
            InitializeComponent();
        }
public static string gonderilecekveri;

Form 1 Load ----

gonderilecekveri adında string bir değişken tanımladım. Tanımlamak için kodu sınıfların dışına yazıyorum. Butona basınca öncelikle textboxtaki yazıyı  "gonderilecekveri" değişkenine aktarmalıyız. Sonrasında ise form2'yi çağırmalıyız:

private void button1_Click(object sender, EventArgs e)
2        {
3            gonderilecekveri = textBox1.Text;
4            Form2 f2 = new Form2();
5            f2.Show();
6        }

1,2,6.satırlar butonun tıklanması olayıdır. Butona çift tıkladığımızda burası otomatik oluşturulacaktır.
3.satır, textboxtaki yazıyı tanımladığımız değişkene atıyor.
4.satır, Form2'ye bağlı Form2'nin özelliklerini barındıran f2 adında değişken tanımlıyoruz. Burada f2 aslında Form2'nin değişken adı oluyor. Form2 ile işlem yapmak için f2 adını kullanacağız.
5.satırda ise form2 yi çağırıp gösteriyoruz.

- Şimdi ise form2'de tanımladığımız değişkeni kullanalım:

1        private void Form2_Load(object sender, EventArgs e)
2        {
3            label1.Text = Form1.gonderilecekveri;
4        }


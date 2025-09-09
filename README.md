using System;

namespace Tarjeta2025
{
    using System;

    public class Program
    {
        public static void Main(string[] args)
        {
            // Crear una tarjeta con un número y un nombre de usuario
            Tarjeta miTarjeta = new Tarjeta(12345);

            // Mostrar el saldo inicial
            Console.WriteLine("Saldo inicial de la tarjeta:");
            Console.WriteLine($"Saldo: ${miTarjeta.saldo}\n");

            // Cargar saldo en la tarjeta
            Console.WriteLine("Cargando saldo en la tarjeta...");
            miTarjeta.cargarSaldo(5000); // Intentamos cargar $5000
            Console.WriteLine($"Saldo después de cargar: ${miTarjeta.saldo}\n");

            // Crear un colectivo con una tarifa
            Colectivo colectivo = new Colectivo("Línea 12", 100);

            // Mostrar la tarifa del colectivo
            colectivo.mostrar_tarifa();

            // Un pasajero intenta pagar con la tarjeta
            Console.WriteLine("Un pasajero intenta pagar el boleto...");
            colectivo.nuevoPasajero(miTarjeta); // Intenta pagar un boleto con la tarjeta

            // Imprimir el boleto
            Boleto boleto = new Boleto("09/09/2025 14:00", colectivo.tarifa, miTarjeta.nro);
            boleto.imprimir_boleto();
        }
    }



    public class Tarjeta
    {
        public int nro;
        public float saldo;
        float saldoMax = 40000;

        public Tarjeta(int nroNuevo)
        {
            nro = nroNuevo;
            saldo = 0;
        }

        public void cargarSaldo(float saldoACargar)
        {
            if ( (saldo+saldoACargar) >= 40000)
            {
                Console.WriteLine($"El saldo final no puede exceder el valor de '${saldoMax}'. Revisa tu saldo actual y vuelve a intentarlo.");

            }
            else
            {
                saldo += saldoACargar;
                Console.WriteLine($"Se efectuó la carga exitosamente.Tu nuevo saldo es '${saldo}'\n\n");
            }
           
        }

        public void pagarBoleto (float tarifa)
        {
            if( (saldo - tarifa) < 0)
            {
                Console.WriteLine("Saldo insuficiente.");
            }
            saldo -= tarifa;
            Console.WriteLine($"Pago realizado. Nuevo saldo: '${saldo}'");
        }
    }

    public class Colectivo
    {
        string linea;
        public float tarifa;
        float recuento;
        int pagosInvalidos;
        int pagosValidos;

        public Colectivo(string l, float t)
        {
            linea = l;
            tarifa = t;
        }

        public void mostrar_tarifa()
        {
            Console.WriteLine($"Valor tarifa: ${tarifa}\n\n");
        }

        public void nuevoPasajero(Tarjeta tarj)
        {
            if ((tarj.saldo - tarifa) < 0)
            {
                Console.WriteLine("Saldo INSUFICIENTE.\n\n");
                mostrarSaldo(tarj);
                pagosInvalidos++;
            }
            else
            {
                Console.WriteLine("Pago realizado.\n");
                tarj.pagarBoleto(tarifa);
                mostrarSaldo(tarj);
                pagosValidos++;
                recuento += tarifa;
            }
        }
        public void mostrarSaldo (Tarjeta tarj)
        {
            Console.WriteLine($"Saldo Actual: '${tarj.saldo}'\n\n");
        }
    }

    public class Boleto
    {
        string fechaYHora;
        float tarifa;
        int nroTarjeta;

        public Boleto (string fecha, float t, int nroT)
        {
            tarifa = t;
            nroTarjeta = nroT;
            fechaYHora = fecha;
        }

        public void imprimir_boleto()
        {
            Console.WriteLine($"|fecha: {fechaYHora}|tarifa: {tarifa}|nro: {nroTarjeta}\n\n");
        }

    }
}

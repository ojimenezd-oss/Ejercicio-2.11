# Ejercicio-2.11
public class ArticuloCientifico {

    String titulo;
    String autor;
    String[] palabrasClaves = new String[3];
    String publicacion;
    int año;
    String resumen;

    // Constructor con título y autor
    public ArticuloCientifico(String titulo, String autor) {
        this.titulo = titulo;
        this.autor = autor;
    }

    // Constructor con palabras clave, publicación y año
    public ArticuloCientifico(String titulo, String autor,
                              String[] palabrasClaves,
                              String publicacion, int año) {

        this(titulo, autor);
        this.palabrasClaves = palabrasClaves;
        this.publicacion = publicacion;
        this.año = año;
    }

    // Constructor con resumen
    public ArticuloCientifico(String titulo, String autor,
                              String[] palabrasClaves,
                              String publicacion, int año,
                              String resumen) {

        this(titulo, autor, palabrasClaves, publicacion, año);
        this.resumen = resumen;
    }

    // Método para imprimir los datos del artículo
    public void imprimir() {

        System.out.println("Título del artículo = " + titulo);
        System.out.println("Autor del artículo = " + autor);

        System.out.println("Palabras clave = ");
        for (int i = 0; i < palabrasClaves.length; i++) {
            System.out.println(palabrasClaves[i]);
        }

        System.out.println("Publicación = " + publicacion);
        System.out.println("Año = " + año);
        System.out.println("Resumen = " + resumen);
    }

    // Método principal
    public static void main(String[] args) {

        String[] palabras = {"Física", "Espacio", "Tiempo"};

        ArticuloCientifico articulo = new ArticuloCientifico(
                "La teoría especial de la relatividad",
                "Albert Einstein",
                palabras,
                "Anales de Física",
                1913,
                "Las leyes de la física son las mismas en todos los sistemas de referencia inerciales."
        );

        articulo.imprimir();
    }
}

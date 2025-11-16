# Data-lake-
import boto3
import pandas as pd

# Creat um cliente S3
s3 = boto3.client('s3')

# Carregar dados em um dataframe
df = pd.read_csv('dados.csv')

# Carregar dados em um bucket S3
s3.put_object(Body=df.to_csv(index=False), Bucket='meu-data-lake', Key='dados.csv')
import org.apache.spark.sql.Dataset;
import org.apache.spark.sql.Row;
import org.apache.spark.sql.SparkSession;

public class ProcessarDados {
    public static void main(String[] args) {
        // Creat um SparkSession
        SparkSession spark = SparkSession.builder().appName("ProcessarDados").getOrCreate();

        // Carregar dados em um dataframe
        Dataset<Row> df = spark.read().parquet("adl:                                                                     

                          
        df = df.filter(df.col("//meu-data-lake.azuredatalakestore.net/meu-data-lake/dados.parquet");

        // Processar dados
        df = df.filter(df.col("idade").gt(18));

                                          
        df.write().parquet("// Salvar dados em um novo arquivo
        df.write().parquet("adl://meu-data-lake.azuredatalakestore.net/meu-data-lake/dados-processados.parquet");
    }
}
SELECT *
FROM `meu-data-lake.dados`
WHERE idade > 18;
import org.apache.hadoop.fs.FileSystem
import org.apache.hadoop.conf.Configuration

object CarregarDados {
  def main(args: Array[String]) {
    // Creat um FileSystem
    val fs = FileSystem.get(new Configuration())

    // Carregar dados em um arquivo
    val dados = fs.open(new Path("hdfs:                            

                      
    val linhas = dados.readLines()

                                      
    val novoArquivo = fs.create(new Path("hdfs://meu-data-lake/dados-processados.txt"))
    novoArquivo.write(linhas.mkString("\n"))
    novoArquivo.close()
  }
}

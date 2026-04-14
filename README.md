import javax.swing.*;
import java.awt.*;
import java.awt.event.KeyAdapter;
import java.awt.event.KeyEvent;

public class SimpleGame extends JPanel implements Runnable {

    // Fenster-Einstellungen
    private static final int WIDTH = 800;
    private static final int HEIGHT = 600;
    
    // Spieler-Variablen
    private int playerX = WIDTH / 2;
    private int playerY = HEIGHT / 2;
    private final int playerSize = 50;
    private final int speed = 10;

    private boolean running = true;

    public SimpleGame() {
        // Fokus auf das Panel setzen, damit Tasten erkannt werden
        setFocusable(true);
        setPreferredSize(new Dimension(WIDTH, HEIGHT));

        // KeyListener für WASD Steuerung
        addKeyListener(new KeyAdapter() {
            @Override
            public void keyPressed(KeyEvent e) {
                int key = e.getKeyCode();
                if (key == KeyEvent.VK_W) playerY -= speed;
                if (key == KeyEvent.VK_S) playerY += speed;
                if (key == KeyEvent.VK_A) playerX -= speed;
                if (key == KeyEvent.VK_D) playerX += speed;
            }
        });
    }

    @Override
    protected void paintComponent(Graphics g) {
        super.paintComponent(g);
        // Hintergrund zeichnen
        g.setColor(Color.WHITE);
        g.fillRect(0, 0, WIDTH, HEIGHT);

        // Spieler zeichnen (Blaues Quadrat)
        g.setColor(Color.BLUE);
        g.fillRect(playerX, playerY, playerSize, playerSize);
    }

    @Override
    public void run() {
        while (running) {
            repaint(); // Bildschirm neu zeichnen
            try {
                Thread.sleep(16); // ca. 60 FPS
            } catch (InterruptedException e) {
                e.printStackTrace();
            }
        }
    }

    public static void main(String[] args) {
        JFrame frame = new JFrame("Java WASD Game");
        SimpleGame game = new SimpleGame();
        
        frame.add(game);
        frame.pack();
        frame.setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE);
        frame.setLocationRelativeTo(null);
        frame.setVisible(true);

        // Spiel-Thread starten
        new Thread(game).start();
    }
}

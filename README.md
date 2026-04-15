import javax.swing.*;
import java.awt.*;
import java.awt.event.*;
import java.util.ArrayList;

public class JumpRun extends JPanel implements ActionListener, KeyListener {

    Timer timer = new Timer(15, this);

    int playerX = 50;
    int playerY = 300;
    int velY = 0;
    boolean onGround = false;

    int gravity = 1;
    int jumpPower = -15;

    int cameraX = 0;

    boolean gameOver = false;
    boolean win = false;

    class Platform {
        int x, y, w, h;
        Platform(int x, int y, int w, int h) {
            this.x = x; this.y = y; this.w = w; this.h = h;
        }
    }

    ArrayList<Platform> platforms = new ArrayList<>();

    public JumpRun() {

        JFrame frame = new JFrame("Jump & Run - Goku Edition");
        frame.setSize(800, 400);
        frame.setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE);
        frame.add(this);
        frame.addKeyListener(this);
        frame.setVisible(true);

        // Level
        platforms.add(new Platform(0, 350, 200, 50));
        platforms.add(new Platform(250, 300, 100, 20));
        platforms.add(new Platform(400, 250, 100, 20));
        platforms.add(new Platform(550, 350, 100, 50));
        platforms.add(new Platform(700, 280, 100, 20));
        platforms.add(new Platform(900, 220, 100, 20));
        platforms.add(new Platform(1100, 350, 200, 50));

        timer.start();
    }

    public void actionPerformed(ActionEvent e) {

        if (!gameOver && !win) {

            velY += gravity;
            playerY += velY;

            onGround = false;

            for (Platform p : platforms) {
                if (playerX + 30 > p.x - cameraX &&
                    playerX < p.x - cameraX + p.w &&
                    playerY + 30 > p.y &&
                    playerY + 30 < p.y + 20 &&
                    velY >= 0) {

                    playerY = p.y - 30;
                    velY = 0;
                    onGround = true;
                }
            }

            if (playerY > 400) gameOver = true;

            if (playerX > 1100 - cameraX) win = true;

            cameraX = playerX - 150;
        }

        repaint();
    }

    public void paintComponent(Graphics g) {
        super.paintComponent(g);

        // Background
        g.setColor(new Color(135, 206, 235));
        g.fillRect(0, 0, 800, 400);

        // Platforms
        g.setColor(Color.darkGray);
        for (Platform p : platforms) {
            g.fillRect(p.x - cameraX, p.y, p.w, p.h);
        }

        // 🟠 GOKU SKIN (Pixel-Art Style direkt im Code)
        drawGoku(g, playerX, playerY);

        // UI
        g.setColor(Color.black);
        if (gameOver) g.drawString("💀 GAME OVER", 350, 200);
        if (win) g.drawString("🏆 YOU WIN!", 350, 200);
    }

    // 🔥 Goku wird hier gezeichnet
    void drawGoku(Graphics g, int x, int y) {

        // Körper (orange Gi)
        g.setColor(Color.ORANGE);
        g.fillRect(x + 5, y + 10, 20, 25);

        // Gürtel (blau)
        g.setColor(Color.BLUE);
        g.fillRect(x + 5, y + 25, 20, 4);

        // Kopf (Hautfarbe)
        g.setColor(new Color(255, 220, 177));
        g.fillOval(x + 8, y - 5, 14, 14);

        // Haare (Goku spikes)
        g.setColor(Color.ORANGE.darker());
        g.fillRect(x + 6, y - 10, 18, 8);

        // Augen
        g.setColor(Color.BLACK);
        g.fillRect(x + 11, y + 0, 2, 2);
        g.fillRect(x + 16, y + 0, 2, 2);

        // Beine
        g.setColor(Color.ORANGE);
        g.fillRect(x + 6, y + 30, 6, 10);
        g.fillRect(x + 18, y + 30, 6, 10);
    }

    public void keyPressed(KeyEvent e) {

        if (gameOver || win) return;

        if (e.getKeyCode() == KeyEvent.VK_A) {
            playerX -= 10;
        }

        if (e.getKeyCode() == KeyEvent.VK_D) {
            playerX += 10;
        }

        if (e.getKeyCode() == KeyEvent.VK_SPACE && onGround) {
            velY = jumpPower;
        }
    }

    public void keyReleased(KeyEvent e) {}
    public void keyTyped(KeyEvent e) {}

    public static void main(String[] args) {
        new JumpRun();
    }
}
